# Laboratório de Auditoria: Brute Force e Password Spraying

> Projeto educacional de cibersegurança. Execute os testes exclusivamente nas VMs que você controla, em uma rede isolada. Nunca exponha o Metasploitable 2 ou o DVWA à Internet.

## 1. Objetivo

Montar um laboratório com Kali Linux e uma máquina vulnerável para compreender:
- diferença entre brute force, password spraying e credential stuffing;
- enumeração de serviços e usuários;
- como ferramentas modulares, como Medusa, realizam auditorias de autenticação;
- como validar resultados sem confundir uma resposta da ferramenta com acesso efetivo;
- controles de prevenção, detecção e resposta.

## 2. Escopo e autorização

**Alvos permitidos:** somente endereços privados atribuídos às VMs deste laboratório.  
**Rede:** VirtualBox Host-only (rede somente entre host e VMs).  
**Proibido:** testar IPs públicos, redes corporativas, contas reais ou sistemas de terceiros.

Antes de cada execução:
1. confirme o IP da VM alvo;
2. confirme que Kali e alvo estão na rede Host-only;
3. limite os testes a pequenas listas de laboratório;
4. registre data, objetivo, parâmetros e resultado;
5. interrompa se o tráfego sair da rede de laboratório.

## 3. Arquitetura

| Máquina | Função | Rede |
|---|---|---|
| Kali Linux | estação de auditoria | Host-only |
| Metasploitable 2 | alvo de serviços FTP/SMB | Host-only |
| DVWA | alvo web; pode ser instalado em uma VM Linux separada ou na própria VM Kali para o laboratório | Host-only / acesso local |

**Atenção:** Host-only isola as VMs da rede externa, mas ainda permite comunicação com o host. Confira a configuração de cada adaptador no VirtualBox e não adicione uma segunda interface em modo Bridge.

## 4. Preparação

### 4.1 VirtualBox
- Crie/importe a VM Kali Linux.
- Importe a VM Metasploitable 2.
- Em cada VM, abra **Configurações → Rede → Adaptador 1** e selecione **Placa de Rede Exclusiva de Hospedeiro (Host-only Adapter)**.
- Use o mesmo adaptador Host-only nas duas VMs.
- Inicie as máquinas e identifique os endereços IP.

No Kali:
```bash
ip -br addr
```

No Metasploitable 2:
```bash
ifconfig
```

Anote os IPs reais do seu laboratório. Não copie IP de tutorial: o endereço depende da configuração local.

### 4.2 Conectividade e reconhecimento
No Kali, substitua `IP_DO_ALVO` pelo endereço anotado:
```bash
ping -c 3 IP_DO_ALVO
nmap -sV -p 21,139,445 IP_DO_ALVO
```
O objetivo é identificar se FTP (21) e SMB (139/445) estão ativos. Registre apenas os serviços relevantes ao escopo.

### 4.3 Instalar/verificar ferramentas no Kali
```bash
sudo apt update
sudo apt install -y medusa nmap smbclient
medusa -V
medusa -d
```
`medusa -d` lista os módulos disponíveis. Confira se aparecem `ftp`, `smbnt` e `web-form`. A disponibilidade e as opções podem variar conforme a versão instalada.

## 5. Conceitos que devem aparecer na documentação

- **Brute force:** testar várias senhas para uma conta ou conjunto pequeno de contas.
- **Password spraying:** testar uma senha (ou poucas senhas) contra vários usuários, reduzindo a concentração de tentativas por conta.
- **Credential stuffing:** testar pares usuário/senha previamente expostos em outros serviços. Não será executado neste laboratório; explique apenas o conceito e o risco.
- **Enumeração:** coletar informações sobre serviços, compartilhamentos ou nomes de usuários antes de uma auditoria.
- **Wordlist:** arquivo de texto com entradas de teste. Neste projeto, use somente valores artificiais e pequenos.

## 6. Cenário A — FTP no Metasploitable 2

### Objetivo
Verificar, em uma lista minúscula criada para o laboratório, se o serviço FTP aceita alguma combinação de credenciais de teste.

### Preparação
Edite `wordlists/ftp-users.txt` e `wordlists/ftp-passwords.txt` para incluir somente contas/senhas artificiais previamente configuradas e autorizadas no alvo. Não use listas vazadas ou listas extensas.

Confirme o módulo:
```bash
medusa -M ftp -q
```

### Execução controlada
```bash
medusa -h IP_DO_METASPLOITABLE -M ftp \
  -U wordlists/ftp-users.txt \
  -P wordlists/ftp-passwords.txt \
  -t 1 -v 4 \
  -O results/ftp-medusa.log
```

`-t 1` limita a concorrência para tornar o experimento previsível. `-O` grava o log. Não aumente a concorrência para este exercício.

### Validação independente
Se a ferramenta indicar uma combinação válida, faça uma validação manual e autorizada com um cliente FTP, sem publicar a senha:
```bash
ftp IP_DO_METASPLOITABLE
```
Registre se a autenticação foi confirmada, qual evidência foi observada e se o resultado da ferramenta foi reproduzido manualmente. Não inclua senhas válidas em capturas públicas.

## 7. Cenário B — Formulário de autenticação DVWA

### Objetivo
Observar como um formulário web vulnerável responde a tentativas repetidas e comparar o comportamento entre níveis de segurança.

### Preparação
Instale o DVWA a partir do repositório oficial: https://github.com/digininja/DVWA
Mantenha-o acessível somente dentro do laboratório. Faça login no DVWA e configure o nível **Low** apenas para a demonstração inicial. Use uma conta de laboratório e senha artificial.

### Entender o formulário antes de automatizar
No navegador, abra a área **Brute Force** do DVWA. Use as ferramentas de desenvolvedor do navegador para identificar:
- caminho da página;
- método HTTP (GET/POST);
- nomes dos campos;
- parâmetro do botão;
- mensagem exibida para falha;
- presença de token anti-CSRF, cookie de sessão ou outro mecanismo.

Não presuma que todos os formulários usam os mesmos campos. O módulo `web-form` do Medusa é genérico e pode não lidar com tokens CSRF, cookies ou fluxos de sessão específicos.

### Verificar suporte do módulo
```bash
medusa -M web-form -q
```

Se a versão instalada oferecer `web-form`, adapte os parâmetros ao formulário observado. Modelo ilustrativo para um formulário simples, sem token CSRF:
```bash
medusa -h IP_DO_DVWA -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -u USUARIO_DE_TESTE \
  -P wordlists/dvwa-passwords.txt \
  -t 1 -v 4 \
  -O results/dvwa-medusa.log
```

Esse modelo **não é universal**: ajuste o caminho, os campos e o texto de falha conforme a versão e a instalação do DVWA. Se houver token CSRF ou controle de sessão incompatível, documente a limitação e faça a comparação manual com poucas tentativas, em vez de contornar o mecanismo.

### Comparação
Repita a observação nos níveis que a instalação disponibilizar (Low, Medium e High), respeitando o escopo. Compare:
- mensagens de erro;
- atrasos ou bloqueios;
- validação de sessão/token;
- limitação de tentativas;
- registros gerados no servidor.

Não conclua que um nível é seguro apenas porque o Medusa não conseguiu automatizar o formulário: pode ser uma limitação do módulo, não uma mitigação efetiva.

## 8. Cenário C — Enumeração SMB e password spraying

### Objetivo
Entender a exposição de SMB e demonstrar conceitualmente por que uma senha fraca compartilhada por várias contas aumenta o risco.

### Reconhecimento
No Kali:
```bash
nmap -sV -p 139,445 IP_DO_METASPLOITABLE
smbclient -L //IP_DO_METASPLOITABLE -N
```
A enumeração anônima pode estar bloqueada. Registre o resultado sem tentar contornar controles fora do escopo.

### Lista de usuários
Use `wordlists/smb-users.txt` somente com contas artificiais criadas para o laboratório. A lista fornecida é um modelo; confirme que cada conta existe no seu alvo antes de interpretar o resultado.

### Password spraying controlado
O exemplo abaixo demonstra a estrutura de uma auditoria com **uma única senha de laboratório** contra uma lista pequena de usuários. Substitua `SENHA_DE_TESTE` por uma senha artificial previamente definida no laboratório:
```bash
medusa -h IP_DO_METASPLOITABLE -M smbnt \
  -U wordlists/smb-users.txt \
  -p SENHA_DE_TESTE \
  -t 1 -v 4 \
  -O results/smb-spraying.log
```

Confirme primeiro se `smbnt` está listado por `medusa -d` e leia a ajuda específica com `medusa -M smbnt -q`. Se o módulo não estiver disponível ou o serviço do alvo não aceitar esse método, documente a incompatibilidade; não troque por um alvo externo.

### Validação
Para uma conta de teste que você controla, valide a autenticação com:
```bash
smbclient -L //IP_DO_METASPLOITABLE -U USUARIO_DE_TESTE
```
Digite a senha no prompt, em vez de colocá-la diretamente na linha de comando. A listagem de compartilhamentos e o acesso efetivo a um compartilhamento são resultados diferentes; registre exatamente o que foi confirmado.

## 9. Análise dos resultados

Para cada cenário, responda:
1. Qual serviço foi avaliado e qual era o objetivo?
2. Qual era o estado inicial da configuração?
3. Quantas contas e senhas de laboratório foram usadas?
4. O que a ferramenta reportou?
5. O acesso foi confirmado de forma independente?
6. Que evidência sustenta a conclusão?
7. Qual controle teria impedido, limitado ou detectado o comportamento?
8. Quais limitações do teste podem afetar a conclusão?

Não publique credenciais, tokens, cookies, endereços públicos ou dados pessoais.

## 10. Recomendações de mitigação

- Senhas longas, únicas e armazenadas com hash robusto e salt.
- MFA, especialmente para acesso remoto e contas privilegiadas.
- Rate limiting e atraso progressivo após falhas.
- Bloqueio temporário ou proteção adaptativa contra tentativas anômalas, evitando lockout que permita negação de serviço.
- Monitoramento e alertas para falhas repetidas e tentativas distribuídas entre várias contas.
- Desabilitar autenticação anônima e acessos/compartilhamentos desnecessários.
- Restringir SMB por firewall e segmentação; desabilitar SMBv1 quando não for necessário.
- Revisar contas antigas, padrão e privilegiadas.
- Para aplicações web: proteção CSRF, gestão correta de sessão, mensagens de erro não reveladoras e controles de tentativa no servidor.

## 11. Estrutura sugerida do repositório

```text
lab-bruteforce-password-spraying/
├── README.md
├── wordlists/
│   ├── ftp-users.txt
│   ├── ftp-passwords.txt
│   ├── dvwa-passwords.txt
│   └── smb-users.txt
├── docs/
│   ├── conceitos.md
│   ├── ambiente.md
│   ├── plano-de-testes.md
│   └── mitigacoes.md
├── results/
│   └── .gitkeep
└── images/
    └── .gitkeep
```

## 12. Evidências para o GitHub

Inclua capturas que mostrem:
- configuração Host-only das VMs (oculte informações pessoais do host);
- IPs privados das VMs;
- resultado do reconhecimento dos serviços;
- execução limitada do teste e saída relevante;
- validação independente do acesso;
- comparação de comportamento no DVWA;
- conclusão e controles recomendados.

Antes de publicar, revise os logs e imagens para remover senhas, cookies, tokens e outros segredos.

## 13. Conclusão — modelo para preencher

> Neste laboratório, configurei um ambiente isolado com Kali Linux e [alvo(s)]. Avaliei os serviços [serviços] com listas pequenas e controladas. Os testes demonstraram que [resultado observado]. A validação independente confirmou [resultado]. As principais limitações foram [limitações]. Como medidas de mitigação, recomendo [controles]. O exercício reforçou a importância de [aprendizado].

## 14. Referências

- Kali Linux — Medusa: https://www.kali.org/tools/medusa/
- Medusa — documentação do projeto: https://jmk-foofus.github.io/medusa/medusa.html
- Rapid7 — Metasploitable 2: https://docs.rapid7.com/metasploit/metasploitable-2/
- DVWA — repositório oficial: https://github.com/digininja/DVWA
- Nmap Reference Guide: https://nmap.org/book/man.html
- GitHub — Markdown: https://docs.github.com/en/get-started/writing-on-github
