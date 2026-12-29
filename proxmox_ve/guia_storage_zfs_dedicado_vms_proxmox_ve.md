# Guia de Produção: Storage ZFS Dedicado para VMs no Proxmox VE

*Criado em: 11 de junho de 2026*  

Separar os discos das VMs do pool do sistema reduz a disputa de I/O com o próprio Proxmox e deixa a capacidade mais fácil de acompanhar. Os casos que deram origem a este guia foram montados de duas formas: primeiro com um SSD único e mirror planejado para depois, e em outro host com o mirror criado desde o início usando SSDs de tamanhos diferentes.

O procedimento cobre identificação e limpeza dos discos, criação do pool `vmpool` e do dataset `vmpool/data`, cadastro como `vm-zfs` para discos de VMs QEMU e expansão de disco único para mirror. Pode ser aplicado em um nó recém-instalado, antes de criar a primeira VM. A substituição do `rpool` de boot, a recuperação de pools danificados, Ceph, ZFS over iSCSI e os volumes de containers LXC exigem procedimentos próprios.

> **Atenção:** `wipefs`, `sgdisk` e `zpool create` podem destruir definitivamente os dados dos discos informados. Não execute os comandos antes de confirmar modelo, serial, caminho `/dev/disk/by-id/`, ausência de montagens e existência de backup.

Veja também:

- [instalação do Proxmox VE com ZFS mirror](./guia_instalacao_proxmox_zfs_mirror.md);
- [documentação de clusters do Proxmox VE](https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc).

---

## Índice rápido

1. [Arquitetura proposta](#1-arquitetura-proposta)
2. [Escolher a topologia](#2-escolher-a-topologia)
3. [Inventariar os discos e storages](#3-inventariar-os-discos-e-storages)
4. [Validar saúde e ausência de uso](#4-validar-saúde-e-ausência-de-uso)
5. [Preservar dados antigos quando necessário](#5-preservar-dados-antigos-quando-necessário)
6. [Limpar os discos selecionados](#6-limpar-os-discos-selecionados)
7. [Criar um pool inicialmente com um SSD](#7-criar-um-pool-inicialmente-com-um-ssd)
8. [Criar um mirror desde o início](#8-criar-um-mirror-desde-o-início)
9. [Criar o dataset para as VMs](#9-criar-o-dataset-para-as-vms)
10. [Cadastrar o storage no Proxmox](#10-cadastrar-o-storage-no-proxmox)
11. [Validar a configuração e planejar o reboot](#11-validar-a-configuração-e-planejar-o-reboot)
12. [Adicionar o segundo SSD posteriormente](#12-adicionar-o-segundo-ssd-posteriormente)
13. [Operação e monitoramento](#13-operação-e-monitoramento)
14. [Diagnosticar problemas](#14-diagnosticar-problemas)
15. [Checklist final](#15-checklist-final)
16. [Referências](#16-referências)

---

## 1. Arquitetura proposta

O exemplo usa:

```text
Pool ZFS: vmpool
Dataset: vmpool/data
Storage ID no Proxmox: vm-zfs
Nó Proxmox: pve01
```

Todos os nomes são **EXEMPLOS**.

O resultado esperado é:

```text
rpool
└── sistema Proxmox, logs e arquivos locais

vmpool
└── vmpool/data
    ├── discos de VMs
    ├── EFI Disk
    ├── TPM State
    └── Cloud-Init Drive, quando existir
```

O `vmpool` continua sendo storage local. Em cluster, o cadastro aparece na configuração do Datacenter, mas o pool existe apenas no nó onde foi criado. Planeje separadamente a replicação e a movimentação de VMs entre nós.

### 1.1 Antes de começar

Confirme acesso administrativo ao nó e ao console da VM, discos dedicados e um destino de backup fora do `vmpool`. Se o host já estiver em produção, combine a janela da intervenção e o impacto de um eventual reboot.

As consultas de inventário usam ferramentas padrão do Proxmox VE e do Debian, além de `smartctl` e `sgdisk`. Se algum comando estiver ausente, verifique a disponibilidade de `smartmontools` ou `gdisk` nos repositórios configurados do nó antes de prosseguir.

### 1.2 Requisitos de hardware

Para ZFS, os discos precisam aparecer individualmente ao sistema:

- SATA/AHCI;
- NVMe direto;
- HBA;
- JBOD ou Non-RAID compatível.

Não crie RAID virtual na controladora e depois outro mirror no ZFS.

Em produção, SSD com proteção contra perda de energia e boa resistência de escrita é preferível. Quando forem usados SSDs de consumo:

- mantenha UPS;
- evite cache agressivo nas VMs;
- monitore desgaste e erros;
- mantenha backup externo;
- planeje substituição preventiva.

---

## 2. Escolher a topologia

Nos dois cenários, faça as etapas 3 a 6. Na criação, siga **apenas uma** das etapas 7 ou 8 e retome na etapa 9. A etapa 12 fica para uma janela futura, se você começar com disco único.

### 2.1 SSD único agora, mirror depois

```text
vmpool
└── SSD A
```

Vantagens:

- permite começar com um disco;
- separa imediatamente o I/O das VMs;
- o segundo SSD pode ser anexado depois.

Risco:

- não há redundância;
- a falha do SSD interrompe todas as VMs armazenadas nele;
- backup e restauração precisam estar testados.

### 2.2 Mirror desde o início

```text
vmpool
└── mirror-0
    ├── SSD A
    └── SSD B
```

Vantagens:

- redundância desde a criação;
- não exige resilver inicial posterior;
- permite manutenção de um membro por vez.

Limite:

- a capacidade útil é determinada pelo menor disco;
- mirror de 1 TB com 2 TB entrega aproximadamente 1 TB bruto;
- o espaço excedente do maior membro não aumenta a capacidade do mirror.

Mirror não substitui backup. Erro lógico, exclusão, ransomware ou corrupção propagada pode afetar os dois membros.

---

## 3. Inventariar os discos e storages

Execute os comandos deste guia no terminal do nó Proxmox como `root`, salvo quando a etapa indicar o painel. `DISCO_A` e `DISCO_B` são variáveis que guardam os caminhos persistentes dos discos físicos.

**1. Identifique os discos e seus caminhos persistentes.**

```bash
lsblk -e7 -o NAME,PATH,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINTS,MODEL,SERIAL
```

Confira o modelo, o número de série e o tamanho dos SSDs. Na árvore de cada disco, observe as partições, as assinaturas na coluna `FSTYPE` e os pontos de montagem em `MOUNTPOINTS`.

```bash
ls -l /dev/disk/by-id/
```

Relacione o destino de cada link à coluna `PATH` da saída anterior. Links `ata-`, `scsi-` e `wwn-` que resolvem para o mesmo dispositivo são nomes diferentes do mesmo disco. Anote um link do disco inteiro para usar na etapa 3.1. Os links terminados em `-partN` correspondem a partições.

**2. Confira os pools ZFS existentes.**

```bash
zpool status -P
```

Veja a topologia, o estado e o caminho completo dos dispositivos de cada pool ativo. A opção `-P` pode mostrar caminhos como `/dev/sda3` quando o pool registra esse nome. Cruze cada partição com o disco físico mostrado pelo `lsblk` e mantenha todos os discos do pool do sistema, como o `rpool`, fora do procedimento.

```bash
zpool list
```

Confira os nomes, a capacidade e a saúde dos pools ativos. Se já houver um pool chamado `vmpool`, identifique sua finalidade antes de seguir para a criação do novo pool.

```bash
zpool import
```

Sem argumentos, o comando lista os pools disponíveis para importação. `no pools available to import` indica que essa consulta não encontrou um pool importável. Se um dos SSDs candidatos aparecer como membro de um pool, pare o procedimento para esse disco até confirmar a origem do pool e se os dados precisam ser preservados.

**3. Confira os storages cadastrados no Proxmox.**

```bash
pvesm status
```

Confira o ID, o tipo e o estado dos storages no nó. Se `vm-zfs` já aparecer, identifique o cadastro antes de usar esse ID nas próximas etapas.

```bash
cat /etc/pve/storage.cfg
```

Confira qual pool ou caminho cada storage usa. Em entradas do tipo `zfspool`, observe o campo `pool`, que pode apontar para um pool inteiro ou para um dataset.

Monte uma tabela antes de agir:

| Função | Modelo | Serial | By-ID | Tamanho |
|---|---|---|---|---:|
| Sistema Proxmox | confirmar | confirmar | confirmar | confirmar |
| SSD A do vmpool | confirmar | confirmar | confirmar | confirmar |
| SSD B do vmpool | confirmar | confirmar | confirmar | confirmar |
| Instalador ou mídia externa | confirmar | confirmar | confirmar | confirmar |

O disco do sistema nunca deve ser usado nas variáveis destinadas ao `vmpool`.

### 3.1 Definir os caminhos persistentes

No mesmo terminal, substitua o caminho de **EXEMPLO** pelo link inteiro do SSD A anotado na tabela.

```bash
DISCO_A="/dev/disk/by-id/ata-SSD_A_MODELO_SERIAL"
```

Essa variável será usada nas próximas etapas. Se for criar o mirror agora, defina também o caminho do SSD B com o segundo link real.

```bash
DISCO_B="/dev/disk/by-id/ata-SSD_B_MODELO_SERIAL"
```

Use a checagem abaixo no SSD A. Para validar o SSD B, repita cada consulta trocando `"$DISCO_A"` por `"$DISCO_B"`.

```bash
readlink -e -- "$DISCO_A"
```

O resultado deve ser o dispositivo já identificado na tabela. Se o link não resolver, pare e confira o caminho. Use o link By-ID nos comandos de criação.

```bash
lsblk -o NAME,PATH,SIZE,TYPE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS "$DISCO_A"
```

Compare modelo, serial e tamanho. A primeira linha do dispositivo deve indicar `TYPE=disk`, com as partições abaixo, se existirem. No mirror, confirme que os dois links resolvem para discos distintos.

As variáveis valem apenas na sessão atual. Após logout ou reboot, defina novamente os caminhos e repita a identificação antes de reutilizá-los.

---

## 4. Validar saúde e ausência de uso

Faça as checagens locais do dispositivo abaixo para o SSD A. No mirror, repita também para o SSD B, substituindo a variável nos comandos.

### 4.1 Conferir SMART

```bash
smartctl -a "$DISCO_A"
```

Confira o estado geral, a temperatura, o desgaste, os erros de mídia ou de interface e o histórico de autotestes que o dispositivo expuser. Use os indicadores próprios do modelo. Se o diagnóstico estiver inacessível pela controladora ou houver sinais de falha, investigue antes de usar o disco.

Ao interpretar o desgaste, confira o significado de `VALUE` e `RAW_VALUE` para o modelo. Em SSDs Crucial/Micron que usam o atributo 202 dessa forma, `VALUE` representa a porcentagem estimada restante e `RAW_VALUE` representa a porcentagem usada. Um autoteste concluído sem erro indica que ele passou naquele momento. [Referência SMART da Micron](https://www.smartmontools.org/raw-attachment/ticket/812/tnfd22_client_ssd_smart_attributes.pdf#page=21)

### 4.2 Conferir assinaturas e partições

```bash
wipefs -n "$DISCO_A"
```

Lista as assinaturas reconhecidas no dispositivo em modo de consulta. Uma assinatura ZFS, LVM, RAID ou de filesystem exige identificar a origem. Se o inventário mostrou partições, consulte também cada partição pelo caminho real.

```bash
sgdisk -p "$DISCO_A"
```

Mostra o layout de partições reconhecido. Em um disco sem tabela reconhecida, `Creating new GPT entries in memory.` seguido de uma lista sem partições é compatível com um disco sem GPT. Com `-p`, a estrutura mostrada fica em memória, inclusive o GUID exibido nessa situação. Compare com `lsblk` e `wipefs -n`. Se houver aviso de tabela inválida ou partições detectadas, identifique a origem antes de prosseguir.

```bash
blkid "$DISCO_A"
```

Procure o tipo e os identificadores reconhecidos. Sem saída, ainda valem as outras consultas e a inspeção das partições.

### 4.3 Conferir montagens, swap e processos

```bash
findmnt --output SOURCE,TARGET,FSTYPE
```

Compare as origens montadas com o disco e seus dispositivos filhos mostrados pelo `lsblk`. Inclua volumes LVM, RAID e outros dispositivos intermediários visíveis na árvore.

```bash
cat /etc/fstab
```

Procure referências aos discos, aos UUIDs e aos rótulos identificados no inventário. Uma entrada pode estar configurada mesmo com o filesystem desmontado.

```bash
swapon --show
```

Confira se o SSD ou algum dispositivo que depende dele está servindo como swap.

Antes de executar o próximo comando, confirme que `DISCO_A` contém o caminho definido na etapa 3.1.

```bash
fuser -av "${DISCO_A}"
```

Procure linhas com PID ou indicação de uso pelo kernel. A opção `-a` pode mostrar só o nome do dispositivo, sem nenhum PID. Nessa situação, o `fuser` pode retornar código 1. Mensagens de uso ou erro indicam que a consulta precisa ser corrigida antes de prosseguir. Se houver partições, repita para os respectivos caminhos. Use o resultado junto das checagens de montagem, swap, storages e pools. Se houver uso ou dúvida sobre o vínculo, pare.

### 4.4 Conferir VMs, containers e storages

```bash
qm list
```

Identifique as VMs do nó. Para as que usam disco físico repassado, compare os caminhos cadastrados com os dispositivos candidatos.

```bash
pct list
```

Identifique containers do nó e confira os que possam usar dispositivos ou pontos de montagem no SSD.

```bash
grep -rEn '/dev/(disk/|sd[a-z]|nvme|mapper/|md)' /etc/pve/qemu-server/ /etc/pve/lxc/
```

Procure referências diretas aos dispositivos nas configurações locais. Se houver outra forma de identificar os discos no seu ambiente, compare também esses caminhos. Sem correspondências, ainda confira o vínculo indireto pelos storages e pools listados na etapa 3. Se um volume de VM, container ou backup depender do disco, mantenha-o fora da limpeza.

---

## 5. Preservar dados antigos quando necessário

Se as etapas 3 e 4 revelarem uma partição, assinatura ou pool antigo, registre qual disco e volume foram encontrados. Um pool `DEGRADED` ainda pode conter dados recuperáveis.

1. Identifique a origem e confirme quem usa ou usava o volume.
2. Se houver dados a preservar, use o procedimento próprio do filesystem ou do pool para acessar a origem em modo somente leitura, quando aplicável.
3. Copie os dados para outro dispositivo e valide que a cópia pode ser lida ou restaurada.
4. Confirme que os discos selecionados podem ser apagados. Se não for possível confirmar a origem ou a recuperação, pare antes da etapa 6.

Se os discos estiverem livres e não houver dados a preservar, prossiga para a limpeza.

---

## 6. Limpar os discos selecionados

> **Operação destrutiva:** faça a preparação de um disco por vez. No caminho de disco único, use somente o SSD A. Para criar o mirror desde o início, conclua a validação do A antes de repetir a sequência para o B. Na expansão futura da etapa 12, execute esta sequência **somente para o novo SSD B**.

Defina o alvo da limpeza. Para preparar o SSD A:

```bash
DISCO_LIMPEZA="${DISCO_A}"
```

Essa variável passa a apontar para o SSD A. Para preparar o SSD B, inclusive se estiver vindo da etapa 12, use esta atribuição no lugar da anterior:

```bash
DISCO_LIMPEZA="${DISCO_B}"
```

Essa variável passa a apontar para o SSD B. O disco do sistema e qualquer membro de um pool ativo ficam fora desta operação.

```bash
readlink -e -- "${DISCO_LIMPEZA}"
```

Confirme que o caminho resolve para o disco inteiro que você autorizou apagar.

```bash
lsblk -o NAME,PATH,SIZE,TYPE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS "${DISCO_LIMPEZA}"
```

Compare mais uma vez com a tabela de identificação. Se o serial divergir, houver montagem ou o dispositivo estiver em uso, pare.

Os três comandos seguintes só executam a operação se `DISCO_LIMPEZA` apontar para um dispositivo de bloco. Se o caminho estiver vazio, incorreto ou tiver deixado de existir, a proteção pode bloquear a operação sem mostrar mensagem. Nesse caso, volte à seleção do disco e confira o caminho e o serial.

```bash
test -b "$DISCO_LIMPEZA" && sgdisk --zap-all "$DISCO_LIMPEZA"
```

Remove as tabelas de partição GPT e MBR do disco selecionado. Se falhar ou indicar que a nova tabela não foi reconhecida pelo kernel, investigue antes de continuar.

```bash
test -b "$DISCO_LIMPEZA" && wipefs -a "$DISCO_LIMPEZA"
```

Remove as assinaturas que o `wipefs` encontrar no disco inteiro. Esse passo prepara o dispositivo para reutilização e não apaga de forma segura o conteúdo anterior. Em caso de erro, pare e confirme se ainda há algum uso do disco.

```bash
test -b "$DISCO_LIMPEZA" && blockdev --rereadpt "$DISCO_LIMPEZA"
```

Solicita a releitura da tabela ao kernel. Se falhar, identifique a causa antes de criar o pool.

```bash
udevadm settle
```

Aguarda o processamento dos eventos de dispositivos antes da próxima consulta.

```bash
wipefs -n "$DISCO_LIMPEZA"
```

A saída deve ficar vazia. Se aparecer uma assinatura, identifique-a antes de seguir.

```bash
lsblk -o NAME,PATH,TYPE,FSTYPE,MOUNTPOINTS "$DISCO_LIMPEZA"
```

Confirme que o kernel enxerga apenas o disco, sem partições, montagens ou tipos de filesystem associados.

```bash
unset DISCO_LIMPEZA
```

Limpa a seleção temporária. Para preparar outro SSD, volte ao início desta etapa e selecione o novo alvo. Ao terminar, siga para a etapa 7 ou 8, ou volte à etapa 12 se estiver expandindo um pool existente.

---

## 7. Criar um pool inicialmente com um SSD

Use esta seção se escolheu começar com um único SSD. Com as checagens das etapas 3 a 6 concluídas, crie o `vmpool`. Se o ZFS recusar o disco, investigue o motivo antes de tentar de novo.

```bash
zpool create \
  -o ashift=12 \
  -o autotrim=on \
  -o autoreplace=off \
  -o autoexpand=on \
  -O compression=lz4 \
  -O atime=off \
  -O acltype=posixacl \
  -O xattr=sa \
  -O dnodesize=auto \
  -O mountpoint=none \
  vmpool \
  "$DISCO_A"
```

O comando cria um vdev de disco único. A etapa 8 detalha as propriedades usadas nos dois cenários.

```bash
zpool status -P vmpool
```

Confira se o pool e o único membro esperado aparecem `ONLINE`, sem erros de leitura, escrita ou checksum. Com o disco correto confirmado, pule a etapa 8 e vá para a etapa 9. A inclusão do segundo SSD fica para a etapa 12.

O ZFS pode criar automaticamente partições `part1` e `part9` no disco inteiro. Isso é esperado em pool de dados e não transforma o dispositivo em disco de boot do Proxmox.

---

## 8. Criar um mirror desde o início

Use esta seção no lugar da etapa 7 quando os dois SSDs já estiverem preparados. Depois de comprovar que o mirror está saudável, passe à etapa 9.

```bash
zpool create \
  -o ashift=12 \
  -o autotrim=on \
  -o autoreplace=off \
  -o autoexpand=on \
  -O compression=lz4 \
  -O atime=off \
  -O acltype=posixacl \
  -O xattr=sa \
  -O dnodesize=auto \
  -O mountpoint=none \
  vmpool mirror \
  "$DISCO_A" \
  "$DISCO_B"
```

O comando cria um único vdev espelhado. Nos dois caminhos de criação, `ashift=12` usa alinhamento de 4 KiB, `autotrim=on` habilita TRIM automático, `autoreplace=on` permite substituição automática quando a plataforma reconhecer um novo dispositivo na mesma localização, e `autoexpand=on` permite expandir quando todos os membros necessários suportarem a capacidade maior. A expansão de disco único para mirror continua sendo feita com `zpool attach`.

No dataset raiz, `compression=lz4` habilita compressão, `atime=off` evita atualizações de horário de acesso, e `acltype=posixacl`, `xattr=sa` e `dnodesize=auto` ajustam os metadados de filesystems ZFS. `mountpoint=none` deixa o dataset raiz sem montagem como filesystem do host.

```bash
zpool status -P vmpool
```

Confira se `mirror-0` contém os dois SSDs selecionados e se o mirror e os membros estão `ONLINE`, sem erros de leitura, escrita ou checksum. Se aparecerem dois discos no mesmo nível, pare antes de gravar dados.

```bash
zpool list vmpool
```

Compare a capacidade do pool com a do menor SSD. A saída usa unidades diferentes das capacidades anunciadas pelo fabricante e a disponibilidade efetiva também sofre desconto de metadados.

---

## 9. Criar o dataset para as VMs

Crie o dataset que vai agrupar os volumes das VMs.

```bash
zfs create -o mountpoint=none vmpool/data
```

O Proxmox vai criar dispositivos de bloco ZFS, chamados zvols, sob esse dataset. O dataset pai fica com `mountpoint=none` e herda as demais propriedades aplicáveis do dataset raiz.

```bash
zfs get compression,atime,acltype,xattr,dnodesize,mountpoint vmpool vmpool/data
```

Confira se ambos aparecem e se `vmpool/data` tem `mountpoint=none`. Na coluna `SOURCE`, verifique de onde vêm as propriedades herdadas.

---

## 10. Cadastrar o storage no Proxmox

Cadastre o dataset como storage local para discos de VM. No comando de **EXEMPLO**, troque `pve01` pelo nome do nó exibido na árvore do Datacenter. Essa restrição é especialmente importante em cluster.

```bash
pvesm add zfspool vm-zfs \
  --pool vmpool/data \
  --content images \
  --sparse 1 \
  --nodes pve01
```

`vm-zfs` é o ID exibido no Proxmox, `vmpool/data` é o destino ZFS e `images` restringe o cadastro aos discos das VMs. `--sparse 1` habilita provisionamento fino. Em cluster, `--nodes` limita o uso ao nó que contém o pool. Mantenha desabilitada a opção de storage compartilhado.

```bash
pvesm status --storage vm-zfs
```

No nó com o pool, confira se `vm-zfs` aparece com tipo `zfspool` e status `active`. Se estiver inativo, consulte a etapa 14.2 antes de colocar o storage em uso.

```bash
grep -A8 '^zfspool: vm-zfs$' /etc/pve/storage.cfg
```

Confirme as linhas do bloco `vm-zfs`, em especial o dataset, o tipo de conteúdo e o nó permitido. A saída pode incluir o início do cadastro seguinte.

---

## 11. Validar a configuração e planejar o reboot

Antes de colocar o storage em uso, confira a topologia e as propriedades do pool.

```bash
zpool status -P vmpool
```

O pool e os dispositivos esperados devem aparecer `ONLINE`, sem erros conhecidos de dados. Compare a topologia com a escolhida na etapa 2.

```bash
zpool get ashift,autotrim,autoreplace,autoexpand vmpool
```

Compare os valores com a configuração das etapas 7 e 8. Espera-se `ashift=12` e as três opções automáticas em `on`.

```bash
zfs list -r vmpool
```

Confirme que `vmpool/data` existe. Use também a checagem do Proxmox da etapa 10 para confirmar o storage ativo.

### 11.1 Reboot controlado

Se for um host novo, aproveite para testar a importação do pool antes de gravar os primeiros discos de VM. Em produção, planeje a janela, o desligamento ou a realocação dos workloads existentes e o acesso pelo console. Se a janela ainda não estiver disponível, registre a pendência e combine quando a validação será feita.

```bash
reboot
```

A sessão será encerrada. Aguarde o retorno do nó e entre novamente antes de repetir as checagens da etapa 11 e consultar o storage.

```bash
systemctl --failed
```

Investigue falhas novas, especialmente as de importação ZFS ou dos serviços do Proxmox. Se o pool ou o storage não voltar a ficar ativo, resolva o problema antes de colocar o storage em uso.

---

### 11.2 Encerrar a implantação

Com o `vmpool` íntegro, o dataset `vmpool/data` presente e o `vm-zfs` ativo, o storage está pronto para receber discos de VMs. Em um nó recém-instalado, selecione `vm-zfs` no campo **Storage** da etapa **Disks** quando criar a primeira VM.

Se o host já tem VMs e você quer mover seus discos para o novo storage, consulte a referência de `qm disk move` no [manual do Proxmox VE](https://pve.proxmox.com/pve-docs/qm.1.html). A inclusão de um segundo SSD, quando planejada, pode ser feita posteriormente pela etapa 12.

---

## 12. Adicionar o segundo SSD posteriormente

Use esta etapa quando o `vmpool` tiver exatamente um vdev simples, com um único SSD. Se a topologia for diferente, pare e confirme qual alteração é necessária. Valide um backup externo antes de começar.

### 12.1 Identificar o membro atual

```bash
zpool status -P vmpool
```

Confirme que o pool está `ONLINE`, sem falhas e sem scrub ou resilver em andamento. Anote o caminho que aparece na linha do membro atual e confira qual é seu disco físico na árvore do `lsblk`.

```bash
MEMBRO_ATUAL="/dev/disk/by-id/ata-SSD_ATUAL_MODELO_SERIAL-part1"
```

Substitua o valor de **EXEMPLO** pelo caminho apresentado no status. Se a linha do membro terminar em `-part1`, conserve o sufixo na variável usada pelo `attach`.

### 12.2 Identificar e preparar somente o SSD novo

```bash
DISCO_B="/dev/disk/by-id/ata-SEGUNDO_SSD_MODELO_SERIAL"
```

Use o link real do **disco inteiro novo**. Confirme que o SSD B e o disco físico que contém `MEMBRO_ATUAL` têm seriais diferentes. Links com nomes diferentes podem apontar para o mesmo disco.

```bash
lsblk -b -o NAME,PATH,TYPE,SIZE,MODEL,SERIAL
```

Compare o tamanho em bytes dos dois **discos físicos**, pelas linhas `TYPE=disk`. Para este procedimento, escolha um SSD novo de tamanho igual ou superior ao disco físico do membro atual. A capacidade anunciada no rótulo pode esconder diferenças pequenas entre modelos.

Faça as checagens das etapas 3 a 5 com foco no SSD B. Quando chegar à etapa 6, aplique a sequência inteira **somente a `DISCO_B`**. O membro atual do `vmpool` permanece em uso.

### 12.3 Anexar o disco e acompanhar o resilver

```bash
zpool status -P vmpool
```

Antes de anexar, reconfirme que o membro atual é o mesmo que você anotou, que está `ONLINE` e que nenhum scrub ou resilver começou durante a preparação.

```bash
zpool attach vmpool "$MEMBRO_ATUAL" "$DISCO_B"
```

O comando converte o vdev simples em mirror e inicia o resilver. Se o ZFS recusar o SSD, investigue o caminho, a capacidade ou as assinaturas antes de tentar novamente. Use `attach` para formar o espelho. `zpool add` criaria outro vdev.

```bash
watch -n 5 zpool status -P vmpool
```

Acompanhe a linha `scan` e os estados dos dois SSDs. Use `Ctrl+C` para sair da tela. Até concluir, evite reinicialização, remoção de disco, scrub ou outra mudança de topologia.

### 12.4 Validar o mirror

```bash
zpool status -P vmpool
```

Confirme que o resilver terminou sem erros e que os dois membros aparecem `ONLINE` sob o mesmo `mirror-0`.

```text
vmpool
└── mirror-0
    ├── SSD atual  ONLINE
    └── SSD novo   ONLINE
```

Se os discos aparecerem fora de `mirror-0`, houver erros ou a reconstrução continuar em andamento, não considere a redundância validada.

```bash
zpool list vmpool
```

Confira a capacidade do pool. Um SSD novo maior que o anterior adiciona redundância, e a capacidade útil continua limitada pelo membro menor. Use as consultas da etapa 11 para validar novamente o dataset e o storage no Proxmox.

---

## 13. Operação e monitoramento

Faça as consultas no nó que contém o pool. Estabeleça os valores de referência em um dia normal para poder reconhecer mudanças de capacidade, saúde e latência.

### 13.1 Saúde

```bash
zpool status -x vmpool
```

Use na checagem de rotina. Se o pool não aparecer saudável ou a consulta falhar, confira o estado detalhado.

```bash
zpool status -v vmpool
```

Confira o estado dos membros, a última atividade de scrub ou resilver e os erros conhecidos de dados. Se houver erros, registre a saída antes de tomar qualquer ação.

### 13.2 Capacidade

```bash
zpool list vmpool
```

Acompanhe `ALLOC`, `FREE` e `CAP` para avaliar a ocupação física do pool.

```bash
zfs list -r vmpool
```

Veja quais datasets e volumes mais consomem espaço.

```bash
pvesm status --storage vm-zfs
```

Confira a visão do Proxmox sobre o armazenamento disponível para as VMs. Com provisionamento fino, a soma dos tamanhos virtuais pode superar a capacidade física. Configure alertas que deixem tempo para agir antes de esgotar o espaço. O limite depende do crescimento das VMs e da quantidade de espaço usada por snapshots.

### 13.3 I/O e latência

```bash
zpool iostat -v vmpool 1
```

Observe as operações e a taxa de leitura e escrita por membro durante a carga que quer analisar. Encerre com `Ctrl+C` antes da próxima consulta.

Se precisar de latência por dispositivo, verifique se `iostat` está disponível no nó. Se estiver ausente, a instalação de `sysstat` é opcional. Faça a instalação apenas quando a alteração de pacotes estiver autorizada para o host.

```bash
apt update
```

Atualiza os índices de pacotes. Resolva erros de repositório antes de instalar.

```bash
apt install sysstat
```

Instala a ferramenta `iostat`. Revise o resumo de pacotes antes de confirmar.

```bash
iostat -xz 1
```

Observe `r_await` e `w_await` nos dispositivos físicos do pool sob carga. Considere a primeira amostra acumulada desde o boot e compare as seguintes com a referência do ambiente. Encerre com `Ctrl+C`.

### 13.4 SMART

Use `zpool status -P vmpool` e o inventário da etapa 3 para identificar os discos que fazem parte do pool hoje. Se estiver em outra sessão, defina novamente os caminhos reais conforme a etapa 3.1 antes de consultar o SMART.

```bash
smartctl -a "$DISCO_A"
```

Compare temperatura, desgaste e erros com o histórico do SSD A. A etapa 4.1 indica o que observar.

```bash
smartctl -a "$DISCO_B"
```

Consulte o SSD B somente se ele já fizer parte do mirror e a variável apontar para o membro correto. Compare a evolução de cada SSD com seu próprio histórico.

### 13.5 Scrub

```bash
systemctl list-timers --all
```

Procure timers de scrub ZFS e confira se já existe agendamento para o pool. Evite sobrepor duas rotinas.

```bash
zpool status vmpool
```

Na linha `scan`, confirme que não há scrub nem resilver em andamento. Só inicie manualmente em janela apropriada para a carga de I/O adicional.

```bash
zpool scrub vmpool
```

Solicita a verificação do pool. Repita a consulta de status para acompanhar e, ao final, confirmar se o scrub encerrou sem erros.

### 13.6 Backups

Mantenha backups em PBS ou outro destino fora do host. Confira o resultado dos jobs, proteja as cópias críticas contra exclusão e teste a restauração em ambiente separado. Um único SSD exige atenção especial ao tempo de recuperação, pois sua falha interrompe o acesso às VMs do pool.

---

## 14. Diagnosticar problemas

### 14.1 O disco está ocupado

Refaça o inventário da etapa 3 e as checagens da etapa 4 para o **disco que reportou o erro**. Correlacione partições, montagens, swap, pools e referências nas VMs. Confirme também se há volumes LVM, RAID ou outros dispositivos dependentes na árvore do `lsblk`. Avance apenas depois de identificar a origem do uso e liberar o disco de forma planejada.

### 14.2 O storage aparece inativo

No nó que contém o pool:

```bash
zpool status -P vmpool
```

Confira se o pool está importado e saudável. Se ele não aparecer, use a consulta de pools importáveis da etapa 3 e identifique o dispositivo antes de agir.

```bash
zfs list vmpool/data
```

Confira se o dataset existe. Se estiver ausente em um host que já tinha VMs nesse storage, investigue a causa antes de recriar o dataset.

Confira o cadastro com os comandos da etapa 10. Verifique se o campo `pool` aponta para o dataset certo, se o storage está habilitado e se o nó está autorizado no campo `nodes`.

### 14.3 O pool ONLINE possui apenas um disco

```bash
zpool status -P vmpool
```

Um disco listado diretamente sob `vmpool` indica a topologia simples. Se for o cenário planejado, use a etapa 12 para incluir o segundo SSD. Se você esperava um mirror, confirme primeiro o histórico do pool e se algum membro ficou indisponível.

### 14.4 O zpool attach falha

Leia a mensagem do comando e compare com as etapas 12.1 e 12.2. Confira a identidade e o tamanho em bytes do SSD novo, a ausência de assinaturas e montagens e o caminho exato do membro atual. Se um scrub ou resilver estiver ativo, aguarde a conclusão e valide a saúde do pool. Resolva a causa antes de repetir o `attach`.

### 14.5 O pool está enchendo

Comece pelas checagens de capacidade da etapa 13.2 para separar a ocupação física do provisionamento virtual.

```bash
zfs list -r -t snapshot vmpool/data
```

Confira quais snapshots existem no dataset das VMs e quanto espaço é atribuído a cada um. Compare as referências dos volumes com a configuração das VMs no Proxmox para identificar cópias antigas e diferenciar seu consumo do crescimento normal das VMs. Confirme o vínculo com a VM, as dependências e o backup antes de remover volumes ou snapshots.

---

## 15. Checklist final

### Antes da criação

- [ ] discos confirmados por modelo e serial;
- [ ] caminhos By-ID conferidos;
- [ ] disco do sistema excluído da operação;
- [ ] SMART analisado;
- [ ] montagens, `fstab`, processos e swap conferidos;
- [ ] pools antigos e dados preservados;
- [ ] backup dos dados a preservar validado, quando aplicável;
- [ ] topologia single-disk ou mirror escolhida conscientemente;
- [ ] diferença de capacidade entre os membros compreendida.

### Depois da criação

- [ ] `vmpool` está `ONLINE`;
- [ ] todos os membros esperados aparecem;
- [ ] `ashift=12` e `autotrim=on`;
- [ ] `vmpool/data` existe;
- [ ] `vm-zfs` está ativo;
- [ ] o storage aceita discos de VMs e a restrição de nó está correta;
- [ ] importação após reboot validada ou agendada para a próxima janela;
- [ ] monitoramento e alertas configurados.

### Operação

- [ ] capacidade do pool está sendo monitorada;
- [ ] SMART e scrub fazem parte da rotina;
- [ ] quando já houver VMs no pool, o backup externo e a restauração foram testados;
- [ ] no cenário de disco único, a inclusão do segundo SSD está planejada;
- [ ] quando houve inclusão de um segundo SSD, o resilver concluiu sem erros e os dois membros aparecem em `mirror-0`.

---

## 16. Referências

### Proxmox VE

- Storage ZFS local: https://github.com/proxmox/pve-docs/blob/master/pve-storage-zfspool.adoc
- Administração de storages: https://pve.proxmox.com/pve-docs/chapter-pvesm.html
- Backend ZFS do Proxmox VE: https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/ZFSPoolPlugin.pm

### OpenZFS

- `zpool create`: https://openzfs.github.io/openzfs-docs/man/master/8/zpool-create.8.html
- Propriedades de pools: https://openzfs.github.io/openzfs-docs/man/master/7/zpoolprops.7.html
- `zpool attach`: https://openzfs.github.io/openzfs-docs/man/master/8/zpool-attach.8.html
- Alteração da topologia do pool: https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/Changing%20Pool%20Layout.html

---

## Créditos

Autor: Paulo Rocha  
Repositório: https://github.com/PauloNRocha/tutoriais-infra-linux
