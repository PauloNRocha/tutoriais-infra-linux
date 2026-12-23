# Guia de Produção: Instalação do Proxmox VE com ZFS Mirror

*Criado em: 06 de janeiro de 2026*  

Quando fiz essa instalação, o equipamento usado foi um Dell PowerEdge com uma PERC H330 e dois SSDs. O procedimento, porém, não depende de ser um servidor Dell: ele também serve para outros fabricantes, desde que o Proxmox consiga enxergar os dois discos individualmente e sem um volume RAID criado por uma controladora de hardware.

O foco é a instalação bare metal do Proxmox VE, com o próprio sistema no `rpool` em ZFS mirror. São abordados discos SATA, SAS ou NVMe ligados diretamente, controladoras em modo HBA/JBOD/Non-RAID e, como exemplo prático, a preparação de uma Dell PERC H330. Cluster, HA, migração de máquinas virtuais e hardening completo ficam fora deste guia.

> **Atenção:** a instalação apaga os discos selecionados. Só prossiga depois de confirmar os SSDs pelo modelo, número de série e capacidade, além de possuir backups restauráveis fora do servidor.

---

## Índice rápido

1. [Cenários de armazenamento](#1-cenários-de-armazenamento)
2. [Antes de começar](#2-antes-de-começar)
3. [Baixar e conferir a ISO do Proxmox VE](#3-baixar-e-conferir-a-iso-do-proxmox-ve)
4. [Gravar o pendrive de instalação](#4-gravar-o-pendrive-de-instalação)
5. [Acessar o firmware e a controladora](#5-acessar-o-firmware-e-a-controladora)
6. [Preparar os discos para o ZFS](#6-preparar-os-discos-para-o-zfs)
7. [Instalar o Proxmox em ZFS mirror](#7-instalar-o-proxmox-em-zfs-mirror)
8. [Validar o primeiro boot](#8-validar-o-primeiro-boot)
9. [Avaliar o aviso de segurança L1TF](#9-avaliar-o-aviso-de-segurança-l1tf)
10. [Atualizar o host e proteger o acesso inicial](#10-atualizar-o-host-e-proteger-o-acesso-inicial)
11. [Problemas comuns](#11-problemas-comuns)
12. [Checklist final](#12-checklist-final)
13. [Referências](#13-referências)

---

## 1. Cenários de armazenamento

Para criar o `rpool` em mirror, o instalador precisa enxergar dois discos físicos separados. Isso pode ser obtido de algumas formas:

- SSDs SATA ligados diretamente às portas da placa-mãe, normalmente em modo AHCI;
- SSDs NVMe apresentados diretamente pelo hardware;
- discos SAS ou SATA conectados a um HBA;
- controladora configurada em modo HBA, JBOD ou Non-RAID, desde que cada disco continue visível individualmente ao sistema operacional.

O ambiente usado como base tinha:

- servidor Dell PowerEdge;
- PERC H330 conectada aos discos;
- PERC S130 também apresentada nas configurações do equipamento;
- dois SSDs de 1 TB convertidos para Non-RAID;
- instalação do Proxmox VE diretamente no hardware;
- `rpool` criado em ZFS RAID1, também chamado de mirror;
- acesso presencial ao equipamento e acesso remoto pela iDRAC.

No mirror, os mesmos dados são gravados nos dois SSDs. A capacidade útil fica próxima à capacidade de apenas um deles, mas o sistema consegue continuar operando se um membro do espelho falhar.

Sempre que possível, use dois discos de mesma capacidade e características semelhantes. Se os tamanhos forem diferentes, o mirror ficará limitado ao menor membro.

### 1.1 Por que não criar RAID virtual antes do ZFS

O ZFS precisa controlar diretamente os discos para acompanhar erros, ordenar gravações e administrar a redundância. Colocar o ZFS sobre um volume RAID criado pela controladora esconde parte desse funcionamento e adiciona outra camada de cache e gerenciamento.

Não crie um RAID1 na controladora para depois instalar um ZFS mirror sobre esse volume. O mirror deve ser criado pelo próprio ZFS usando os dois discos físicos.

No Dell usado como referência, a solução foi manter a PERC H330 e converter cada SSD para **Non-RAID**, deixando os discos visíveis individualmente para o instalador do Proxmox.

> **Limite deste cenário:** o Proxmox prefere um HBA apropriado ou uma controladora em modo equivalente a IT. O uso da H330 em Non-RAID foi a alternativa disponível e testada neste equipamento, mas não deve ser entendido como garantia para qualquer modelo de PERC, firmware ou backplane.

---

## 2. Antes de começar

Separe uma janela de manutenção e confirme os itens abaixo:

- backup completo das VMs e demais dados do host;
- pelo menos uma cópia do backup fora do servidor;
- teste de leitura ou restauração de uma amostra do backup;
- acesso presencial ou console remoto funcional, como iDRAC, iLO ou IPMI;
- credenciais administrativas do firmware e da controladora, quando houver;
- dois SSDs identificados por modelo, série e capacidade;
- pelo menos 8 GB de RAM para a base do ZFS, além da memória necessária para as VMs;
- IP, prefixo de rede, gateway e DNS que serão usados pelo Proxmox;
- nome completo do host, por exemplo `pve01.exemplo.net` (**EXEMPLO**);
- pendrive que possa ser apagado.

O valor de 8 GB é uma referência mínima para começar com ZFS, não um dimensionamento completo do servidor. CPU, memória, rede e armazenamento precisam ser calculados de acordo com as VMs e a margem operacional esperada.

Não use como única cópia um backup conectado permanentemente ao mesmo servidor. Se o host, a controladora ou a alimentação causar perda de dados, essa cópia pode ser afetada junto com o ambiente original.

### 2.1 Registrar o estado anterior

Se o sistema antigo ainda inicia, registre ao menos:

- endereços IP e rotas;
- configuração das interfaces e bridges;
- inventário das VMs;
- localização dos backups;
- modelo e número de série dos discos;
- configuração atual da controladora, quando houver.

Fotografias das telas do firmware e da controladora também ajudam caso seja necessário reconstruir alguma configuração.

---

## 3. Baixar e conferir a ISO do Proxmox VE

Faça as etapas 3 e 4 no computador de administração antes de mudar a controladora ou desligar o servidor. Os exemplos de terminal usam Linux. Para preparar o pendrive no Windows, siga as instruções oficiais de gravação e volte na etapa 5. [Preparar a mídia de instalação do Proxmox VE](https://pve.proxmox.com/wiki/Prepare_Installation_Media)

Baixe a versão estável pelo portal oficial:

- Downloads: https://www.proxmox.com/en/downloads/proxmox-virtual-environment/
- Diretório oficial de ISOs e assinaturas: https://download.proxmox.com/iso/

O caso original foi executado com a ISO `proxmox-ve_8.4-1.iso`. Como novas versões são publicadas, use a versão estável adequada ao seu ambiente e leia as notas da versão antes de instalar.

### 3.1 Conferir o SHA-256

Entre no diretório onde a ISO foi salva e calcule o hash:

```bash
sha256sum proxmox-ve_VERSION.iso
```

Substitua `proxmox-ve_VERSION.iso` pelo nome completo do arquivo baixado. Compare o resultado completo com o SHA-256 publicado pelo Proxmox para aquela ISO.

Se os valores forem diferentes, não grave nem inicialize a mídia. Apague o arquivo e faça o download novamente por uma conexão confiável.

Para uma verificação criptográfica mais completa, o diretório oficial também fornece a assinatura `.asc` e as instruções para validá-la com a chave da versão correspondente.

---

## 4. Gravar o pendrive de instalação

Conecte o pendrive ao computador usado para preparar a instalação e liste os discos:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINTS
```

Identifique o dispositivo inteiro do pendrive, por exemplo `/dev/sdX`. Não use uma partição como `/dev/sdX1`.

> **Atenção:** o comando abaixo sobrescreve o dispositivo de destino. Se `/dev/sdX` apontar para o disco errado, os dados desse disco serão destruídos.

Feche os arquivos abertos no pendrive. Se `lsblk` mostrar uma partição montada, ejete ou desmonte essa partição pelo gerenciador de arquivos. Rode `lsblk` novamente e confirme que o destino inteiro é o pendrive e que suas partições estão sem ponto de montagem. No mesmo diretório citado na etapa 3.1, substitua o nome da ISO e o dispositivo pelos valores que acabou de conferir.

```bash
sudo dd if=proxmox-ve_VERSION.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Ao terminar, garanta que as gravações foram concluídas:

```bash
sync
```

Remova o pendrive com segurança.

---

## 5. Acessar o firmware e a controladora

Com o pendrive pronto, passe ao servidor. Se houver um sistema em uso, confirme a janela de manutenção e as cópias da etapa 2 antes de reiniciar. Use o monitor local ou o console remoto do equipamento.

As teclas e os menus variam conforme o fabricante, a geração do servidor e a controladora instalada. Procure as opções relacionadas a:

- configuração de armazenamento;
- modo SATA, normalmente AHCI ou RAID;
- HBA ou JBOD;
- gerenciamento dos discos físicos;
- volumes RAID existentes;
- ordem e modo de boot.

No Dell PowerEdge usado neste procedimento apareceram estas opções:

- `F2`: System Setup;
- `F10`: Lifecycle Controller;
- `Ctrl+R`: utilitário de configuração da PERC.

### 5.1 Confirmar o caminho real dos discos

Antes de alterar qualquer configuração, confirme se os discos estão:

- ligados diretamente à placa-mãe;
- conectados a um HBA;
- conectados a uma controladora RAID;
- apresentados por mais de uma controladora configurável no firmware.

No caso do Dell, foram identificadas duas controladoras:

- **PERC S130:** solução de RAID por software apresentada na BIOS;
- **PERC H330:** controladora física à qual os SSDs estavam conectados.

O primeiro erro nesse cenário foi tentar trabalhar na S130. Antes de apagar ou converter qualquer disco, confirme o nome da controladora, a quantidade de unidades, os modelos e as capacidades apresentadas.

### 5.2 Quando redefinir o gerenciamento remoto

Não é necessário restaurar iDRAC, iLO, IPMI ou solução equivalente para instalar o Proxmox. Faça isso somente se o gerenciamento estiver inacessível e não houver uma forma menos invasiva de recuperar o acesso.

Uma restauração de fábrica do gerenciamento remoto normalmente não apaga os discos, mas pode remover usuários, rede, certificados e outras configurações. Consulte o manual do fabricante e registre o estado atual antes de usar essa opção.

---

## 6. Preparar os discos para o ZFS

O resultado necessário é sempre o mesmo: os dois discos devem aparecer individualmente no instalador do Proxmox, sem um RAID virtual intermediário.

### 6.1 Discos ligados diretamente ou em AHCI

Se os SSDs SATA, SAS ou NVMe já aparecem individualmente, não é necessário criar volume ou inicializá-los em uma controladora RAID.

Em placas-mãe que oferecem `AHCI` e `RAID` para as portas SATA, normalmente deve ser usado AHCI. Alterar esse modo pode impedir o boot de um sistema já instalado, portanto faça a mudança somente durante uma implantação planejada e depois de confirmar que os dados podem ser apagados.

### 6.2 HBA, JBOD e Non-RAID

Se houver uma controladora, use o modo que apenas apresenta os discos físicos ao sistema operacional, como:

- HBA;
- IT mode, quando suportado pelo equipamento;
- JBOD;
- Non-RAID por disco.

Os nomes não são equivalentes em todos os fabricantes. Consulte o manual da controladora e confirme se o sistema operacional realmente receberá os discos individualmente.

### 6.3 Caso prático: Dell PERC H330

Entre no utilitário da PERC H330 e procure por Virtual Disks e Physical Disks.

Se **Create Virtual Disk** ou outras ações estiverem indisponíveis, verifique se os SSDs ainda fazem parte de um Virtual Disk antigo ou de uma configuração externa importável.

> **Operação destrutiva:** excluir um Virtual Disk ou converter um disco pode tornar os dados anteriores inacessíveis. Compare modelo, série e capacidade antes de confirmar.

Remova apenas os Virtual Disks que pertencem aos SSDs destinados à nova instalação.

Na PERC H330, o caminho pode aparecer como:

```text
Configuration Management → Convert to Non-RAID Disk
```

Em versões que usam o utilitário acessado por `Ctrl+R`, a opção também pode aparecer no menu aberto com `F2` sobre a controladora ou o disco físico.

Selecione os dois SSDs destinados ao Proxmox e converta cada um para Non-RAID. Ao terminar, confirme que:

- não existe Virtual Disk envolvendo esses SSDs;
- cada SSD aparece separadamente;
- modelo e capacidade correspondem aos discos planejados;
- nenhum disco de dados foi incluído por engano.

Não crie RAID1 na PERC. O espelhamento será criado pelo instalador do Proxmox com ZFS.

---

## 7. Instalar o Proxmox em ZFS mirror

Conecte o pendrive ao servidor e abra as configurações de boot.

O cenário testado usou:

- boot em modo UEFI;
- Secure Boot desabilitado;
- inicialização pelo pendrive;
- opção `Install Proxmox VE`.

O uso de Secure Boot fica fora do escopo deste procedimento. Caso ele seja obrigatório no seu ambiente, confira previamente a documentação da versão instalada e as implicações para módulos adicionais.

### 7.1 Ler e aceitar a licença

A licença é a primeira tela depois que o instalador abre. Leia o texto e avance se estiver de acordo. Se o botão ficar fora da área visível do console:

1. Pressione `Tab` até selecionar o botão de confirmação.
2. Pressione `Enter`.

Esse comportamento pode depender da versão da ISO, da resolução e do console usado. Não é necessário reiniciar a instalação antes de tentar a navegação pelo teclado.

### 7.2 Escolher os discos e o filesystem

Na tela de seleção do destino:

1. Abra as opções do disco.
2. Selecione `ZFS (RAID1)` como filesystem.
3. Marque exatamente os dois SSDs conferidos na etapa 6. No caso da H330, são os discos preparados como Non-RAID.
4. Confira novamente modelo e capacidade.
5. Mantenha os parâmetros padrão do ZFS, salvo se houver planejamento específico para alterá-los.

O instalador usará essa seleção quando você confirmar a instalação no resumo final.

### 7.3 Conferir região e definir a senha de root

Confira país, fuso horário e teclado antes de digitar a senha. Na tela seguinte, crie uma senha forte e exclusiva para `root`, guarde-a no cofre e informe um e-mail administrativo válido.

### 7.4 Definir rede e identidade do host

Use endereço estático e informe:

- hostname completo, por exemplo `pve01.exemplo.net`;
- endereço IP e prefixo;
- gateway;
- servidor DNS funcional.

O hostname deve resolver para o endereço de gerenciamento do servidor. Evite instalar com um nome genérico como apenas `proxmox` se o host fará parte de uma infraestrutura com DNS ou cluster.

### 7.5 Revisar o resumo e iniciar a instalação

Confira a interface de gerenciamento, o endereço IP, o hostname e os dois discos selecionados. Só clique em `Install` quando o resumo corresponder ao planejamento. O instalador particiona os SSDs, cria o `rpool` e instala o sistema. Ao terminar, remova o pendrive e reinicie pelo disco instalado.


---

## 8. Validar o primeiro boot

Comece pelo console local ou remoto do servidor. Entre como `root` com a senha da etapa 7.3. Se o menu do instalador reaparecer, confira se o pendrive foi removido e se a ordem de boot aponta para os SSDs. Já no Proxmox instalado, confira a versão:

```bash
pveversion -v
```

Valide o nome e a rede:

```bash
hostname --fqdn
ip -br address
ip route
timedatectl
```

O nome completo deve estar correto, a interface de gerenciamento deve possuir o IP planejado e a rota default deve apontar para o gateway esperado.

### 8.1 Conferir o ZFS mirror

```bash
zpool status -v rpool
zpool list rpool
```

O resultado esperado contém:

- `state: ONLINE`;
- um `mirror` dentro do `rpool`;
- dois membros com estado `ONLINE`;
- `errors: No known data errors`.

Um pool `ONLINE` com apenas um membro não corresponde ao objetivo deste procedimento.

### 8.2 Conferir discos, partições e boot

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,PARTTYPE,MOUNTPOINTS
ls -l /dev/disk/by-id/
proxmox-boot-tool status
```

Confirme que os dois SSDs possuem o particionamento esperado e que as partições de boot aparecem no `proxmox-boot-tool status` quando o host utiliza essa ferramenta.

### 8.3 Conferir serviços principais

```bash
systemctl --failed
systemctl status pveproxy pvedaemon pvestatd --no-pager
```

Para verificar erros importantes do boot atual:

```bash
journalctl -p warning -b --no-pager
```

Nem todo aviso indica falha, mas erros de disco, ZFS, rede, certificados ou serviços do Proxmox precisam ser entendidos antes de colocar VMs no host.

---

## 9. Avaliar o aviso de segurança L1TF

Consulte esta etapa se o host usar um processador Intel afetado ou apresentar um aviso como:

```text
kvm_intel: L1TF CPU bug present and SMT on
```

Esse aviso não impede necessariamente o funcionamento do Proxmox, mas também não deve ser ignorado como se fosse apenas uma mensagem estética. O risco e a mitigação dependem do processador, do microcode, do kernel, do uso de SMT e principalmente de as VMs serem confiáveis ou executarem cargas de terceiros.

Confira o estado informado pelo kernel:

```bash
cat /sys/devices/system/cpu/vulnerabilities/l1tf
dmesg -T | grep -i l1tf
```

Antes de alterar parâmetros do kernel ou desabilitar SMT:

1. atualize BIOS, firmware e microcode conforme o modelo do servidor;
2. mantenha o Proxmox atualizado;
3. identifique se o host executará apenas VMs administrativas confiáveis ou cargas de terceiros;
4. avalie o impacto de desempenho das mitigações;
5. registre a decisão adotada.

Não aplique parâmetros copiados de outro servidor sem conferir o processador e o resultado apresentado pelo kernel.

---

## 10. Atualizar o host e proteger o acesso inicial

A interface web fica disponível em:

```text
https://IP_DO_SERVIDOR:8006
```

No primeiro acesso, use:

```text
Usuário: root
Realm: Linux PAM
```

O certificado inicial é gerado pelo próprio Proxmox, portanto o navegador pode apresentar um aviso até que um certificado confiável seja configurado.

### 10.1 Atualizar os pacotes

No painel, abra `Nó → Updates → Repositories` e confira se o canal Proxmox selecionado corresponde à assinatura do host. Se precisar corrigir a seleção, veja a [conferência dos repositórios no guia de hardening](./guia_hardening_proxmox_ve.md#23-conferir-os-repositórios-antes-de-instalar-pacotes). Para atualizar pelo terminal do host, comece pelo índice:

```bash
apt update
```

Com o índice atualizado sem erros, execute:

```bash
apt full-upgrade
```

Leia a relação de pacotes e eventuais avisos antes de confirmar. Depois, verifique se há necessidade de reinicialização por atualização de kernel, ZFS ou microcode.

### 10.2 Não expor a administração diretamente à internet

Durante a implantação:

- permita SSH e porta `8006/TCP` somente a partir da rede administrativa ou VPN;
- mantenha uma sessão de console ou iDRAC disponível enquanto ajustar o firewall;
- não aplique política DROP antes de criar e testar as regras de acesso;
- não desative o acesso de emergência antes de validar outra conta administrativa;
- não habilite atualizações automáticas sem avaliar o impacto no hipervisor.

Com o primeiro boot validado, siga o [guia de hardening](./guia_hardening_proxmox_ve.md) para configurar a conta administrativa, o SSH e o firewall mantendo uma rota de recuperação.

---

## 11. Problemas comuns

### 11.1 Os SSDs não aparecem separadamente no instalador

Possíveis causas:

- os discos ainda pertencem a um Virtual Disk;
- a controladora continua apresentando apenas o volume RAID;
- o modo SATA permanece configurado como RAID;
- a controladora selecionada não é aquela conectada aos SSDs;
- existe configuração externa pendente.

Volte ao firmware ou ao utilitário da controladora e confirme que cada SSD está sendo exposto individualmente. Na H330 usada como exemplo, isso significa deixar os discos em Non-RAID. Não prossiga enquanto o instalador não apresentar os dois discos separadamente.

### 11.2 As opções da controladora aparecem desabilitadas

Verifique se existe Virtual Disk antigo ou associação anterior dos discos. No caso Dell, confirme também que você não entrou na configuração da S130 quando os SSDs estão ligados à H330.

### 11.3 A interface web não responde

No console do servidor, confira:

```bash
ip -br address
ip route
systemctl status pveproxy pvedaemon --no-pager
ss -lntp | grep ':8006'
journalctl -u pveproxy -u pvedaemon -b --no-pager
```

Também valide se o firewall da rede administrativa permite `8006/TCP` e se o endereço usado no navegador corresponde ao IP configurado no host.

### 11.4 O `rpool` aparece degradado

Não coloque VMs em produção antes de identificar o motivo:

```bash
zpool status -v rpool
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE
journalctl -k -b --no-pager | grep -Ei 'zfs|ata|scsi|error|fail'
```

Confirme cabos, baias, estado dos discos e configuração da PERC. Não execute `zpool detach`, `replace` ou limpeza de assinaturas sem identificar com certeza o membro correto.

---

## 12. Checklist final

Antes de considerar a instalação pronta:

- [ ] os backups anteriores estão guardados fora do servidor;
- [ ] os dois SSDs aparecem individualmente para o instalador;
- [ ] não existe RAID virtual da controladora por baixo do `rpool`;
- [ ] o host está com nome completo e IP estático corretos;
- [ ] `zpool status -v rpool` mostra mirror com dois membros `ONLINE`;
- [ ] o ZFS não informa erros conhecidos de dados;
- [ ] as partições de boot foram conferidas;
- [ ] o `proxmox-boot-tool status` não apresenta erro;
- [ ] `systemctl --failed` não apresenta falha sem explicação;
- [ ] a Web UI abre pela rede administrativa;
- [ ] SSH e Web UI não estão expostos livremente à internet;
- [ ] o alerta L1TF, se presente, foi avaliado;
- [ ] o host foi atualizado antes de receber as VMs;
- [ ] o acesso por iDRAC ou console continua disponível para emergência.

---

## 13. Referências

### Proxmox VE

- Downloads oficiais: https://www.proxmox.com/en/downloads/proxmox-virtual-environment/
- ISOs, hashes e assinaturas: https://download.proxmox.com/iso/
- Administração do ZFS no Proxmox: https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#chapter_zfs
- Instalação do Proxmox VE: https://github.com/proxmox/pve-docs/blob/master/pve-installation.adoc

### Caso prático com Dell PERC H330

- Conversão de discos físicos para Non-RAID: https://www.dell.com/support/manuals/en-us/poweredge-rc-h330/perc_9_ug/converting-physical-disks-to-non-raid-disk
- Manuais da PERC H330: https://www.dell.com/support/product-details/en-us/product/poweredge-rc-h330/resources/manuals

### L1TF

- Documentação do kernel Linux: https://docs.kernel.org/admin-guide/hw-vuln/l1tf.html

---

## Créditos

Autor: Paulo Rocha  
Repositório: https://github.com/PauloNRocha/tutoriais-infra-linux
