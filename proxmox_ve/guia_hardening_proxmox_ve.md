# Guia de Produção: Hardening do Proxmox VE sem Perder o Acesso

*Criado em: 06 de janeiro de 2026*  

Depois de instalar o Proxmox, minha prioridade é separar o acesso usado no dia a dia da conta de emergência, fechar a administração para redes não autorizadas e garantir que qualquer mudança possa ser desfeita pelo console. O objetivo não é aplicar uma lista genérica de ajustes, mas criar uma base segura sem causar lockout nem interferir nas VMs.

O procedimento usa uma conta `@pve` com autenticação em dois fatores para a interface web, mantém `root@pam` como acesso de emergência, trata o SSH separadamente e configura o firewall nativo do Proxmox de forma progressiva. Não cobre hardening CIS, IDS/IPS, segurança interna das VMs nem exposição pública da Web UI.

> **Atenção:** uma regra errada de firewall ou uma alteração incorreta no SSH pode deixar o host inacessível. Mantenha uma sessão aberta e confirme o funcionamento de outro acesso antes de fechar a sessão atual.

Veja também: [instalação do Proxmox VE com ZFS mirror](./guia_instalacao_proxmox_zfs_mirror.md).

---

## Índice rápido

1. [Resultado esperado](#1-resultado-esperado)
2. [Preparação e rota de recuperação](#2-preparação-e-rota-de-recuperação)
3. [Criar a conta administrativa da Web UI](#3-criar-a-conta-administrativa-da-web-ui)
4. [Ativar autenticação em dois fatores](#4-ativar-autenticação-em-dois-fatores)
5. [Preservar o root como conta de emergência](#5-preservar-o-root-como-conta-de-emergência)
6. [Proteger o acesso SSH](#6-proteger-o-acesso-ssh)
7. [Configurar o firewall nativo do Proxmox](#7-configurar-o-firewall-nativo-do-proxmox)
8. [Adotar uma política segura de atualizações](#8-adotar-uma-política-segura-de-atualizações)
9. [Conferir horário, serviços e logs](#9-conferir-horário-serviços-e-logs)
10. [Revisar usuários e permissões](#10-revisar-usuários-e-permissões)
11. [Checklist final](#11-checklist-final)
12. [Recuperação de acesso](#12-recuperação-de-acesso)
13. [O que ficou fora do escopo](#13-o-que-ficou-fora-do-escopo)
14. [Referências](#14-referências)

---

## 1. Resultado esperado

Ao final, o host ficará com:

- uma conta pessoal `@pve` para a administração diária pela interface web;
- TOTP ou WebAuthn nessa conta, acompanhado de chaves de recuperação;
- `root@pam` preservado e protegido para emergências;
- SSH autenticado por chave;
- senha desabilitada no SSH somente depois de a chave ser testada;
- acesso às portas administrativas restrito à rede de gerenciamento ou VPN;
- firewall nativo do Proxmox ativo;
- atualizações realizadas de forma manual e acompanhada;
- serviços, horário e logs básicos conferidos.

Uma conta com a função `Administrator` continua tendo controle total sobre o Proxmox. Usar uma identidade pessoal melhora rastreabilidade e separação de credenciais, mas não transforma essa conta em acesso de baixo privilégio.

---

## 2. Preparação e rota de recuperação

Use o painel do Proxmox para contas, permissões e firewall. Execute os comandos administrativos no terminal do nó, como `root`. As etapas que usam a estação de administração ou uma nova sessão SSH indicam essa troca de local.

Antes de alterar autenticação, SSH ou firewall, confirme:

- acesso funcional à Web UI;
- acesso SSH atual;
- console local, iDRAC, iLO, IPMI ou console da hospedagem;
- senha atual de `root@pam`;
- horário correto no host e no dispositivo que gerará os códigos TOTP;
- endereço ou rede de onde a administração será feita;
- situação do host: independente ou integrante de cluster.

Não comece se a única forma de acesso for justamente aquela que será modificada.

### 2.1 Manter sessões de segurança

Deixe abertos:

1. uma sessão SSH já autenticada;
2. uma sessão da Web UI;
3. o console local ou remoto do servidor.

Faça os novos testes em outra janela ou em uma sessão privativa do navegador. A sessão já aberta deve permanecer disponível até o checklist final.

### 2.2 Registrar o estado atual

No terminal, registre versão, rede e serviços:

```bash
pveversion -v
hostname --fqdn
ip -br address
ip route
systemctl --failed
```

Confira as contas e ACLs existentes:

```bash
pveum user list
pveum group list
pveum acl list
```

Faça uma cópia da configuração do SSH antes de alterá-la:

```bash
HARDENING_BACKUP="/root/backup-hardening-$(date +%F-%H%M%S)"
install -d -m 0700 "$HARDENING_BACKUP"
cp -a /etc/ssh/sshd_config "$HARDENING_BACKUP/"
if [ -d /etc/ssh/sshd_config.d ]; then
  cp -a /etc/ssh/sshd_config.d "$HARDENING_BACKUP/"
fi
```

Anote o caminho criado e confira a cópia de `sshd_config` e do diretório de arquivos adicionais, se ele existia. Se houver erro de cópia, corrija antes de editar. Mantenha o diretório acessível apenas por `root`.

### 2.3 Conferir os repositórios antes de instalar pacotes

No painel do nó, abra `Updates → Repositories` e confira a série do Debian e o canal Proxmox ativos. Use o canal enterprise quando houver assinatura. Em ambiente sem assinatura, siga as instruções de `no-subscription` da série instalada. Corrija erros como HTTP 401 antes de tentar instalar pacotes. [Repositórios oficiais do Proxmox VE](https://pve.proxmox.com/wiki/Package_Repositories)

---

## 3. Criar a conta administrativa da Web UI

Para a administração diária, use o realm **Proxmox VE authentication server**. A conta criada nesse realm existe no Proxmox, mas não vira automaticamente um usuário Linux e não pode entrar diretamente por SSH.

Os nomes abaixo são exemplos:

```text
Usuário: paulo-admin
Identidade completa: paulo-admin@pve
Grupo: administradores
```

### 3.1 Criar o grupo

Na Web UI, acesse:

```text
Datacenter → Permissions → Groups → Add
```

Preencha:

- **Group ID:** `administradores` (**EXEMPLO**);
- **Comment:** `Administradores do Proxmox`.

### 3.2 Criar o usuário

Acesse:

```text
Datacenter → Permissions → Users → Add
```

Preencha:

- **User name:** `paulo-admin` (**EXEMPLO**);
- **Realm:** `Proxmox VE authentication server`;
- **Group:** `administradores`;
- **Enabled:** marcado;
- **Expire:** sem expiração, quando essa for a política do ambiente;
- **Password:** senha longa, exclusiva e armazenada em gerenciador confiável.

Se a versão da interface não mostrar o grupo durante a criação, salve o usuário, abra **Edit** e associe-o ao grupo `administradores`.

### 3.3 Conceder a função administrativa ao grupo

Acesse:

```text
Datacenter → Permissions → Add → Group Permission
```

Configure:

- **Path:** `/`;
- **Group:** `administradores`;
- **Role:** `Administrator`;
- **Propagate:** habilitado.

Conceder a função ao grupo facilita a manutenção futura e evita criar ACLs diferentes para cada administrador.

### 3.4 Testar antes de continuar

Abra uma janela privativa do navegador e entre com:

```text
Usuário: paulo-admin
Realm: Proxmox VE authentication server
```

Confirme que a conta consegue:

- visualizar o datacenter e o nó;
- abrir o resumo das VMs;
- consultar storages;
- acessar tarefas e logs;
- abrir as áreas administrativas esperadas.

No terminal root, confira:

```bash
pveum user list
pveum acl list
```

Não remova nem desabilite `root@pam`.

---

## 4. Ativar autenticação em dois fatores

O Proxmox permite TOTP, WebAuthn e chaves de recuperação. Para um primeiro hardening, TOTP costuma ser a opção mais simples. WebAuthn é uma boa alternativa, mas funciona melhor quando a interface usa nome DNS e certificado HTTPS confiável.

### 4.1 Configurar TOTP no usuário diário

Com `paulo-admin@pve` autenticado, abra a configuração de dois fatores. Dependendo da versão, ela aparece no menu do usuário ou em:

```text
Datacenter → Permissions → Two Factor
```

Adicione um fator TOTP:

1. gere o segredo;
2. leia o QR Code no aplicativo autenticador;
3. informe o código atual para validar;
4. salve;
5. saia da sessão;
6. teste um novo login com senha e código TOTP.

Se o código for recusado, confira o horário do Proxmox e do celular antes de recriar o fator.

### 4.2 Criar chaves de recuperação

No mesmo painel, gere as chaves de recuperação de uso único.

Guarde-as:

- em cofre de senhas;
- em cópia offline protegida;
- fora do próprio Proxmox;
- separadas do celular usado no TOTP.

Não deixe as chaves apenas em uma VM hospedada no mesmo servidor.

### 4.3 Proteger também a conta de emergência

Depois de testar completamente o usuário diário, configure TFA para `root@pam`. Gere outro conjunto de chaves de recuperação e armazene-o fora do host.

Se a política do ambiente exigir que `root@pam` permaneça como último recurso sem depender do celular, as chaves de recuperação são fundamentais.

### 4.4 Usar um certificado HTTPS confiável

O certificado criado durante a instalação já criptografa a conexão, mas o navegador não consegue confirmar sua identidade sem uma cadeia confiável. Para reduzir o risco de aceitar um certificado errado e para usar WebAuthn de forma previsível, configure um certificado emitido por:

- ACME, quando o host usa um domínio sob seu controle;
- uma autoridade certificadora interna, quando o nome é restrito à rede administrativa.

Antes disso, confirme que o nome usado no navegador resolve para o IP administrativo correto:

```bash
hostname --fqdn
getent ahosts pve01.exemplo.net
```

`pve01.exemplo.net` é um nome de **EXEMPLO**. Substitua pelo FQDN real.

Pela interface, a configuração fica nas áreas de ACME do Datacenter e de certificados do nó. O nome exato dos menus pode variar entre versões:

```text
Datacenter → ACME
Node → System → Certificates
```

Depois da emissão ou importação, confira:

```bash
pvenode cert info
```

Abra uma nova sessão pelo FQDN e confirme a cadeia e o nome apresentados pelo navegador. Não publique `8006/TCP` na internet apenas para obter o certificado; quando necessário, use validação DNS compatível com o provedor do domínio.

A integração ACME do Proxmox cuida da renovação automática. Mesmo assim, mantenha uma notificação para falha de renovação e não habilite WebAuthn antes de testar o certificado nos navegadores usados pela equipe.

---

## 5. Preservar o root como conta de emergência

`root@pam` é a conta administrativa nativa do host. Ela deve permanecer disponível, mas não precisa ser usada em todas as atividades da Web UI.

Adote estas regras:

- não compartilhar a senha;
- não reutilizar a senha do usuário `@pve`;
- guardar a credencial em cofre controlado;
- usar TFA;
- revisar os acessos realizados;
- reservar a conta para recuperação e tarefas que realmente dependam dela.

Desabilitar senha no SSH não impede automaticamente o login de `root@pam` na Web UI. São caminhos de autenticação diferentes: o SSH obedece ao `sshd`, enquanto a interface usa o realm PAM do Proxmox.

---

## 6. Proteger o acesso SSH

Existem dois desenhos válidos:

1. root por chave, reservado para operação e emergência;
2. usuário Linux individual com chave e `sudo`.

Para melhorar a identificação de quem entrou no host, prefiro a segunda opção em servidores independentes. Em cluster, não desabilite root nem altere a porta 22 sem avaliar consoles, migração, replicação e comunicação entre os nós.

### 6.1 Criar um usuário Linux para SSH

Este usuário é separado de `paulo-admin@pve`. Use outro nome para deixar clara a diferença:

```bash
apt update
```

Se o índice foi atualizado sem erro, instale o pacote:

```bash
apt install sudo
```

Com o `sudo` disponível, crie a conta Linux:

```bash
adduser pve-admin
usermod -aG sudo pve-admin
id pve-admin
```

`pve-admin` é um nome de **EXEMPLO**. Defina uma senha forte e exclusiva. Mesmo depois de desabilitar senha no SSH, essa senha continuará sendo usada localmente pelo `sudo`, salvo se outra política tiver sido configurada de forma consciente.

### 6.2 Criar uma chave na estação administrativa

Na estação do administrador:

```bash
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519_proxmox
```

Use uma frase secreta para proteger a chave privada.

Na estação de administração, copie a chave pública. Substitua `IP_DO_PROXMOX` pelo IP de gerenciamento. Se a conta nova ainda não tiver um método de autenticação por SSH, use o console do nó para colocar a chave pública em `~/.ssh/authorized_keys`, na sessão da própria conta. Em seguida, faça o teste de conexão.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_proxmox.pub pve-admin@IP_DO_PROXMOX
```

Teste em outra sessão:

```bash
ssh -o PreferredAuthentications=publickey -i ~/.ssh/id_ed25519_proxmox pve-admin@IP_DO_PROXMOX
```

Já na sessão remota no nó, como `pve-admin`, teste a elevação:

```bash
sudo -v
sudo id
```

O último comando deve mostrar `uid=0(root)`. Não prossiga se a autenticação por chave ou o `sudo` falhar.

### 6.3 Aplicar o hardening do SSH

Confira se a configuração principal carrega os arquivos do diretório `sshd_config.d`:

```bash
grep -nE '^[[:space:]]*Include[[:space:]]+.*/sshd_config\.d/\*\.conf' /etc/ssh/sshd_config
```

Se a linha `Include` não aparecer, não presuma que o arquivo separado será carregado. Nesse caso, revise a configuração principal antes de continuar e confirme obrigatoriamente os valores efetivos com `sshd -T`.

Garanta que o diretório exista:

```bash
install -d -m 0755 /etc/ssh/sshd_config.d
```

Crie o arquivo local:

```bash
nano /etc/ssh/sshd_config.d/99-hardening-local.conf
```

Use:

```conf
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
```

`PermitRootLogin prohibit-password` mantém o acesso root por chave, mas bloqueia senha no SSH. Isso é diferente de `PermitRootLogin no`.

Valide antes de recarregar:

```bash
sshd -t
sshd -T | grep -Ei 'pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin'
```

Avance se `sshd -t` terminar sem erro e o segundo comando mostrar os valores esperados. Em geral, o OpenSSH usa o primeiro valor encontrado para cada opção. Um arquivo anterior ao `99-hardening-local.conf` pode prevalecer. Se o resultado divergir, confira os arquivos incluídos e, quando houver blocos `Match`, valide as opções no contexto da conta e da origem antes de recarregar.

Recarregue sem encerrar as conexões atuais:

```bash
systemctl reload ssh
systemctl status ssh --no-pager
```

Em outra janela, teste novamente:

```bash
ssh -o PreferredAuthentications=publickey -i ~/.ssh/id_ed25519_proxmox pve-admin@IP_DO_PROXMOX
```

Dentro da nova sessão, rode `sudo -v`. Só feche o acesso anterior quando o login por chave e o `sudo` tiverem passado no teste.

Também teste a chave root, caso ela seja mantida como acesso de emergência.

### 6.4 Host independente e cluster

Em host independente, `PermitRootLogin no` pode ser avaliado depois que o usuário com `sudo`, o console remoto e a recuperação local estiverem validados.

Em cluster, mantenha o SSH root por chave e a porta 22 entre os nós, salvo se houver um projeto específico para mudar essa arquitetura. O Proxmox utiliza túneis SSH em consoles, migrações e replicação.

---

## 7. Configurar o firewall nativo do Proxmox

O firewall deve ser ativado em etapas. Primeiro cadastre de onde a administração pode vir; depois ative o mecanismo com política permissiva; somente no final aplique a política de entrada `DROP`.

Este procedimento usa o firewall gerenciado pelo próprio Proxmox. Não misture regras manuais de nftables ou iptables sem conhecer a interação com as regras geradas pela plataforma.

### 7.1 Salvar a configuração atual

Faça uma cópia antes de ativar ou alterar políticas:

```bash
PVE_NODE="$(hostname)"
PVE_FIREWALL_BACKUP="/root/backup-pve-firewall-$(date +%F-%H%M%S)"
install -d -m 0700 "$PVE_FIREWALL_BACKUP"
if [ -d /etc/pve/firewall ]; then
  cp -a /etc/pve/firewall "$PVE_FIREWALL_BACKUP/"
fi
if [ -f "/etc/pve/nodes/${PVE_NODE}/host.fw" ]; then
  cp -a "/etc/pve/nodes/${PVE_NODE}/host.fw" "$PVE_FIREWALL_BACKUP/"
fi
```

A cópia só é feita quando a origem existe. Se algum `cp` falhar, verifique a causa antes de seguir. Anote o diretório e guarde-o até terminar os testes.

Confira também qual rede o Proxmox detectou como local:

```bash
pve-firewall localnet
```

Leia principalmente:

- endereço do nó;
- rede detectada automaticamente;
- valor efetivamente usado como `local_network`;
- redes do cluster, quando houver.

Em um host com endereço público, a detecção automática pode confiar em uma rede maior do que o desejado. Se isso acontecer, não aplique `DROP` até cadastrar o IPSet `management` e revisar o alias `local_network` conforme a documentação da versão instalada.

### 7.2 Definir a rede administrativa

Na Web UI, acesse:

```text
Datacenter → Firewall → IPSet → Create
```

Crie o IPSet com o nome reservado:

```text
management
```

Adicione apenas endereços confiáveis, por exemplo:

```text
192.0.2.0/24
2001:db8:100::/64
```

Essas redes são **EXEMPLOS** reservados para documentação. Substitua pela rede administrativa ou pela VPN real.

Não use `0.0.0.0/0` nem `::/0`. Se o endereço do administrador muda com frequência, prefira uma VPN com faixa previsível.

O IPSet padrão `management` recebe tratamento especial no firewall do Proxmox. Seus membros podem usar os serviços normais de administração do host:

- Web UI em `8006/TCP`;
- SSH padrão em `22/TCP`;
- console VNC no intervalo `5900-5999/TCP`;
- proxy SPICE em `3128/TCP`.

### 7.3 Conferir uma porta SSH personalizada

Confira a porta efetivamente usada:

```bash
sshd -T | awk '$1 == "port" { print $1, $2 }'
ss -lntp | grep sshd
```

O tratamento automático do IPSet `management` considera a porta padrão `22/TCP`. Se o host independente usa outra porta, crie uma única regra de entrada com:

- **Action:** `ACCEPT`;
- **Protocol:** `TCP`;
- **Destination port:** porta SSH real;
- **Source:** `+management`.

Em cluster, a porta 22 faz parte do desenho padrão do Proxmox. Não a altere sem revisar consoles, migrações, replicação e comunicação entre os nós.

### 7.4 Ativar inicialmente com política ACCEPT

Em:

```text
Datacenter → Firewall → Options
```

Configure:

- **Firewall:** `Yes`.

Depois, em:

```text
Node → Firewall → Options
```

Configure inicialmente:

- **Firewall:** `Yes`;
- **Input Policy:** `ACCEPT`;
- **Output Policy:** `ACCEPT`.

Confira pelo terminal:

```bash
pve-firewall compile
pve-firewall status
systemctl status pve-firewall --no-pager
```

Teste Web UI, SSH e console das VMs a partir da rede administrativa.

Se o host estiver em cluster, preserve a rede do Corosync e confira a comunicação entre os nós antes de aplicar `DROP`.

### 7.5 Aplicar a política restritiva

Compile novamente antes de fechar a política:

```bash
pve-firewall compile
```

Não prossiga se houver erro de sintaxe, IPSet inexistente ou regra inválida.

Com a sessão atual ainda aberta, altere no nó:

```text
Node → Firewall → Options → Input Policy → DROP
```

Mantenha `Output Policy` como `ACCEPT` neste hardening inicial.

Imediatamente:

1. recarregue a Web UI em outra janela;
2. abra uma nova sessão SSH;
3. teste o console de uma VM;
4. confira o estado do firewall;
5. verifique se o cluster continua saudável, quando aplicável.

```bash
pve-firewall compile
pve-firewall status
```

Se o host participar de cluster, valide também:

```bash
pvecm status
```

### 7.6 Restringir também no firewall de borda

O firewall do Proxmox não substitui a filtragem da rede. No roteador ou firewall que protege o host:

- não publique `8006/TCP` para a internet;
- não publique `22/TCP` sem necessidade;
- permita administração apenas pela rede interna ou VPN;
- restrinja iDRAC, iLO ou IPMI da mesma maneira;
- mantenha a rede de gerenciamento separada das redes das VMs quando a infraestrutura permitir.

---

## 8. Adotar uma política segura de atualizações

Atualizações do Proxmox podem envolver kernel, ZFS, QEMU e componentes do cluster. Por isso, prefiro execução acompanhada, com leitura da transação e validação depois do reboot.

Confirme os repositórios ativos conforme a etapa 2.3 antes de atualizar.

No terminal do nó, atualize os índices:

```bash
apt update
```

Prossiga apenas se os índices forem carregados sem erro:

```bash
apt full-upgrade
```

Não use apenas `apt upgrade`, porque isso pode deixar uma atualização parcial. Também não acrescente `-y`: leia os pacotes que serão instalados, atualizados ou removidos antes de confirmar.

### 8.1 Não habilitar atualizações automáticas neste guia

`unattended-upgrades` não será configurado. Em um hipervisor, uma atualização automática pode alterar componentes críticos sem que haja janela de manutenção, migração das VMs ou acompanhamento do administrador.

Isso não significa deixar o host desatualizado. Defina uma rotina:

1. verificar atualizações;
2. ler avisos da versão;
3. confirmar backups;
4. aplicar em janela de manutenção;
5. reiniciar quando necessário;
6. validar host, storages, cluster e VMs.

### 8.2 Não remover pacotes automaticamente

Se o APT sugerir pacotes não utilizados, simule primeiro:

```bash
apt autoremove --dry-run
```

Não execute `apt autoremove -y` em um host de produção. Revise cada remoção, principalmente pacotes relacionados a kernel, boot, ZFS, rede e Proxmox.

### 8.3 Validar depois da atualização

```bash
pveversion -v
uname -r
systemctl --failed
```

Se o nó usa ZFS, rode `zpool status -v` e confira se os pools continuam saudáveis. Se houver cluster:

```bash
pvecm status
```

---

## 9. Conferir horário, serviços e logs

### 9.1 Fuso horário e sincronização

Use o fuso adequado ao ambiente. Exemplo para São Paulo:

```bash
timedatectl set-timezone America/Sao_Paulo
timedatectl
```

O campo `System clock synchronized` deve indicar sincronização. Horário incorreto afeta TOTP, certificados, logs e cluster.

### 9.2 Serviços principais

Não é necessário executar `systemctl enable` indiscriminadamente nos serviços que já são administrados pelos pacotes do Proxmox. Confira o estado:

```bash
systemctl status pveproxy pvedaemon pvestatd --no-pager
systemctl --failed
```

Investigue qualquer serviço crítico em estado `failed`.

### 9.3 Logs básicos

Confira o espaço ocupado pelo journal:

```bash
journalctl --disk-usage
```

Veja erros do boot atual:

```bash
journalctl -p err -b --no-pager
```

Veja eventos recentes do SSH e do proxy web:

```bash
journalctl -u ssh --since today --no-pager
journalctl -u pveproxy --since today --no-pager
```

Não apague automaticamente tudo que tiver mais de 14 dias. Logs antigos podem ser necessários para investigar indisponibilidade ou acesso indevido. Ajuste retenção somente depois de definir uma política e, se necessário, encaminhamento para servidor central.

### 9.4 Configurar notificações

O hardening perde parte do valor se uma falha importante ficar registrada apenas na interface. Configure ao menos um destino de notificação fora do próprio host:

```text
Datacenter → Notifications
```

Use SMTP ou outro destino oferecido pela versão instalada. Depois:

1. informe o destino e as credenciais necessárias;
2. envie uma notificação de teste;
3. crie ou revise os matchers;
4. confirme o recebimento fora do Proxmox;
5. documente quem recebe e quem deve agir.

Priorize avisos sobre:

- falha de backup;
- erro em storage ou replicação;
- falha de tarefa agendada;
- problemas de cluster ou HA, quando usados;
- falha na renovação de certificado.

Não considere a configuração pronta apenas porque o botão de teste retornou sucesso. Confira se a mensagem chegou ao destino e se não foi classificada como spam.

---

## 10. Revisar usuários e permissões

### 10.1 Usuários, grupos e ACLs

Liste periodicamente:

```bash
pveum user list
pveum group list
pveum acl list
```

Confira:

- usuários que não trabalham mais no ambiente;
- contas desabilitadas ou expiradas;
- ACLs individuais que poderiam estar em grupos;
- contas com `Administrator` sem necessidade;
- tokens de API antigos;
- contas sem segundo fator;
- grupos sem responsável.

Não remova uma conta apenas porque o nome parece desconhecido. Identifique a origem, a finalidade e as dependências antes de alterar.

Para conferir acessos recentes ao sistema:

```bash
last -ai | head -n 30
```

### 10.2 Tokens de API

Tokens devem pertencer a usuários criados especificamente para cada integração. Não use o token da conta administrativa pessoal em monitoramento, backup ou automação.

Adote estas regras:

- habilitar separação de privilégios;
- conceder somente os caminhos e funções necessários;
- definir expiração quando a integração permitir;
- guardar o segredo em cofre, nunca em script versionado;
- registrar a finalidade e o responsável;
- revogar tokens sem uso;
- rotacionar o segredo quando houver suspeita de exposição.

O segredo é apresentado no momento da criação e deve ser armazenado imediatamente. Para listar e conferir permissões:

```bash
pveum user token list USUARIO@pve
pveum user token permissions USUARIO@pve TOKEN
```

`USUARIO@pve` e `TOKEN` são placeholders. Um token com separação de privilégios nunca recebe permissões superiores às do usuário associado.

---

## 11. Checklist final

- [ ] o console local ou remoto continua acessível;
- [ ] `paulo-admin@pve` foi substituído pelo usuário real;
- [ ] o usuário diário pertence ao grupo administrativo;
- [ ] a função `Administrator` foi atribuída ao grupo no caminho `/`;
- [ ] o login do usuário `@pve` funciona em uma sessão nova;
- [ ] TFA foi testado;
- [ ] as chaves de recuperação estão guardadas fora do Proxmox;
- [ ] o FQDN e o certificado HTTPS foram conferidos;
- [ ] `root@pam` continua acessível para emergência;
- [ ] a chave SSH do administrador foi testada;
- [ ] senha e autenticação interativa estão desabilitadas no SSH;
- [ ] o usuário Linux consegue usar `sudo`, quando essa opção foi adotada;
- [ ] as necessidades de SSH do cluster foram preservadas;
- [ ] a configuração anterior do firewall foi salva;
- [ ] `pve-firewall localnet` foi revisado;
- [ ] o IPSet `management` contém apenas redes reais autorizadas;
- [ ] Web UI, SSH e consoles funcionam a partir da rede administrativa;
- [ ] a política de entrada do nó está em `DROP`;
- [ ] a política de saída permanece em `ACCEPT`;
- [ ] portas administrativas não estão publicadas diretamente na internet;
- [ ] `pve-firewall compile` não informa erro;
- [ ] `pve-firewall status` não informa erro;
- [ ] o host foi atualizado com `apt full-upgrade`;
- [ ] `systemctl --failed` não mostra falhas sem explicação;
- [ ] horário e sincronização estão corretos;
- [ ] uma notificação de teste foi recebida;
- [ ] tokens de API antigos ou excessivos foram revisados;
- [ ] as sessões antigas só foram fechadas depois de todos os testes.

---

## 12. Recuperação de acesso

### 12.1 O usuário `@pve` não entra

Confira:

- realm selecionado na tela de login;
- nome completo do usuário;
- conta habilitada;
- associação ao grupo;
- ACL do grupo;
- horário, se o erro estiver no TOTP.

Pelo console root:

```bash
pveum user list
pveum acl list
```

Se o TFA estiver bloqueado por tentativas inválidas:

```bash
pveum user tfa unlock paulo-admin@pve
```

Substitua o usuário de exemplo pela identidade correta.

### 12.2 O SSH não aceita a chave

Use o console e valide:

```bash
sshd -t
sshd -T | grep -Ei 'pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin'
journalctl -u ssh -n 100 --no-pager
```

Se o arquivo local estiver incorreto, desative-o temporariamente:

```bash
mv /etc/ssh/sshd_config.d/99-hardening-local.conf \
   /etc/ssh/sshd_config.d/99-hardening-local.conf.off
sshd -t
```

Só depois de validar a configuração, recarregue:

```bash
systemctl reload ssh
```

Teste uma nova sessão por chave. Corrija o arquivo antes de reativá-lo.

### 12.3 O firewall bloqueou a administração

Use o console local ou remoto:

```bash
pve-firewall status
pve-firewall stop
```

Com o firewall parado, recupere o acesso, corrija o IPSet ou a regra e valide a configuração. Depois:

```bash
pve-firewall start
pve-firewall status
```

Não deixe o firewall desligado como solução permanente.

---

## 13. O que ficou fora do escopo

Este hardening não configura:

- benchmark CIS completo;
- migração entre os backends disponíveis do firewall;
- regras manuais de nftables;
- Fail2Ban;
- IDS ou IPS;
- autenticação por LDAP, Active Directory ou OpenID Connect;
- implantação de uma autoridade certificadora interna;
- segregação detalhada de funções administrativas;
- firewall individual de cada VM ou container;
- cluster, HA ou QDevice;
- proteção interna dos sistemas convidados.

Esses itens podem ser implantados separadamente quando houver necessidade e capacidade de operação contínua.

---

## 14. Referências

### Proxmox VE

- Gerenciamento de usuários e autenticação: https://github.com/proxmox/pve-docs/blob/master/pveum.adoc
- Atualizações do sistema: https://github.com/proxmox/pve-docs/blob/master/system-software-updates.adoc
- Firewall do Proxmox VE: https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html
- Gerenciamento de cluster e uso de SSH: https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc
- Certificados e ACME: https://github.com/proxmox/pve-docs/blob/master/certificate-management.adoc
- Notificações: https://github.com/proxmox/pve-docs/blob/master/notifications.adoc

### OpenSSH

- Manual do `sshd_config` no Debian: https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html

---

## Créditos

Autor: Paulo Rocha  
Repositório: https://github.com/PauloNRocha/tutoriais-infra-linux
