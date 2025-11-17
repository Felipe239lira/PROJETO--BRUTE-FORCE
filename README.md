                                   PROJETO FORCE BRUTE

<img width="363" height="207" alt="image" src="https://github.com/user-attachments/assets/6de13e43-54cd-4ba9-b1d6-fbf3d772f60a" />
          

Simulação de ataque brute force com duas maquinas virtuais sendo elas: Kali Linux e Metasploitable, no terminal de comandos sera utilizados ferramentas como NMAP e Medusa.

Obs: os comandos e as ferramentas utilizadas nesse projeto são realizada afins de estudos e com ambientes seguro, não repita se não tiver o conhecimento e as ferramentas adequadas para aplicação.

               KALI LINUX:
<img width="959" height="507" alt="image" src="https://github.com/user-attachments/assets/55cc7fe8-d1ca-4b3e-baee-0f10539c62e0" />
  
              METASPLOITABLE:
<img width="959" height="514" alt="image" src="https://github.com/user-attachments/assets/b7785d49-20bc-476c-b5d8-b4430f483a02" />
Obs: Após comando IFCONFIG, foi identificado IP Alvo: 192.168.56.103

    1° Parte: Com IP do alvo, irei realizar o teste de PING e fazer varredura com NMAP para saber quais serviços estão disponiveis: tanto a porta como a versão do serviço.
  
  1° Comando ping: ping -c 3 (IP ALVO)
 
<img width="502" height="238" alt="image" src="https://github.com/user-attachments/assets/a9d7ef99-32fe-4a5e-b5a2-92c73137bb8d" />

Ob: apos o comando, foi visto que 3 pacotes ICMP foram enviados e recebidos, mostrando a disponibilidade.

 2° comando NMAP: nmap -sV -p 21,22,80,445,139 (IP alvo)
 <img width="623" height="154" alt="image" src="https://github.com/user-attachments/assets/3a266b7e-d427-448c-b383-71f6dba7f46b" />

obs: Conforme a imagem acima: apos a varredura foi identificado as portas, serviços e suas versões disponiveis.

    2° Parte: Apos a varredura com NMAP, irei utilizar o teste na porta 21-ftp, verificando com o seguinte comando:
 
 Comando: ftp (IP alvo)
<img width="230" height="100" alt="image" src="https://github.com/user-attachments/assets/8567d172-c2d7-42c6-b494-c8af2cacaec1" />

Obs: Apos o comando foi visto a disponibilidade e a solicitação de usuario e senha, foi realizado teste de acesso com os seguintes usuario e senha: Usuario: admin  Senha: admin, não obtendo exito na tentativa.

    3° Parte: Apos a varredura de porta, irei realizar o ataque a porta 21-ftp, antes irei criar dois arquivos wordlist: um com a lista de usuarios e a outra com a lista de senhas (ambas possiveis nomes e senhas comuns)
 
 1° comando usuario: echo -e 'user\nmsfadmin\nadmin\nroot' > users.text
 
 2° comando senha: echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.text

<img width="375" height="137" alt="image" src="https://github.com/user-attachments/assets/47b9b70d-6eeb-4387-9d22-32220587dcb5" />

Apos a criação da lista, segue abaixo o print dos dois arquivos criados:

<img width="349" height="260" alt="image" src="https://github.com/user-attachments/assets/63128083-0dd4-44b1-8951-4e91924b54c4" />

    4° Parte: Apos a criação dos dois arquivos citados acima,ire realizar o ataque ao alvo com a ferramenta Medusa:
  
  Comando: medusa -h (IP alvo) -U user.txt -P pass.text -M ft -t 6

  <img width="661" height="209" alt="image" src="https://github.com/user-attachments/assets/9d0e3a0c-06e3-4983-8ed1-e0e125a9bb92" />

 Obs: Apos o comando, a ferramenta Medusa realizou combinações de logins e senhas, ao qual foi encontrado com sucesso conforme a imagem acima: 
 Usuario: msfadmin 
 senha: msf admin

    5° Parte: Retornano para o serviço ftp disponivel, foi utilizado o usuario e senha encontrado com sucesso pelo medusa e login realizado com sucesso:

<img width="463" height="80" alt="image" src="https://github.com/user-attachments/assets/bd67a412-31fd-44d2-86d4-adccb7a6d199" />

    6° Parte: Apos ataque ao ftp, irei realizar o ataque aplicado em formulario de logins web do IP alvo.

Segue abaixo o formulario login web:

<img width="955" height="451" alt="image" src="https://github.com/user-attachments/assets/fe1631f9-3214-4c37-8133-0eccda54bf19" />

Obs: Foi realizado tentativa de acesso como teste com usuario: user e senha: 123, mostrando logo em seguia a falha no login, e aberto a barra de navegação parte e desenvolvedor para melhor interpretação.

    7° Parte: Simulando ataque ao IP alvo novamente com Medusa e kali linux, juntamente com arquivos criados na parte 3 do projeto:
 
  Comando:  medusa -h (IP alvo) -U user.txt -P pass.text -M http \
 -m PAGE: '/dvwa/login.php' \
 -m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
 -m 'FAIL=Login failed' -t 6

 <img width="742" height="420" alt="image" src="https://github.com/user-attachments/assets/e7bd6e94-6f86-48f3-b3e0-a1e452d65e20" />

Obs: Apos ataque com medusa, conforme a imagem acima, me foi retornado algumas credenciais com usuarios e senhas que obteve exito em acesso.

    8° Parte  (Final): Apos ataque com medusa e descobri as credenciais, retornado ao formulario de login web e realizado o acesso.

<img width="937" height="452" alt="image" src="https://github.com/user-attachments/assets/5a5ec6fc-b33b-4fb8-b399-a560a9382481" />

Obs: Apos algumas tentativas que as credenciais utilizadas, obtive exito com a seguinte: Usuario: admin  Senha: password. Necessario fechar a pagina ou recarregar para verificação das credenciais que o medusa mostrou ou rodar o ultimo comando e testar.

         📚 Aprendizados do Projeto
🔎 Reconhecimento e mapeamento
Ping: confirmou a disponibilidade do alvo (resposta ICMP).

Nmap: identificou portas abertas e versões de serviços, mostrando como mapear a superfície de ataque.

🔐 Testes de acesso inicial
Tentativa manual de login via FTP mostrou a importância de validar credenciais antes de automatizar ataques.

Entendimento de como serviços expostos podem ser explorados.

🗂️ Criação de wordlists
Produção de listas de usuários e senhas comuns reforçou o conceito de força bruta e como combinações simples podem comprometer sistemas inseguros.

Aprendeu a manipular arquivos no terminal para alimentar ferramentas de ataque.

⚙️ Uso da ferramenta Medusa
Automatização de tentativas de login em serviços como FTP e HTTP (formulário web).

Entendimento da sintaxe e parâmetros da ferramenta (host, wordlists, módulo de ataque, threads).

Demonstração prática de como credenciais fracas podem ser descobertas rapidamente.

✅ Validação de credenciais
Teste bem-sucedido de login no FTP e posteriormente no formulário web mostrou a importância de confirmar resultados obtidos por ferramentas automáticas.

Percebeu que credenciais padrão ou simples (ex.: admin:password, msfadmin:msfadmin) são extremamente vulneráveis.

🌐 Segurança aplicada
O projeto reforça a necessidade de ambientes controlados (máquinas virtuais como Kali e Metasploitable).

Demonstra como ataques de força bruta funcionam na prática, mas também evidencia a importância de medidas de defesa:

Uso de senhas fortes e únicas

Bloqueio de tentativas repetidas (rate limiting)

Monitoramento de acessos suspeitos

Desativação de serviços desnecessários

🎯 Conclusão
Você aprendeu na prática:

Como mapear serviços expostos em uma rede.

Como credenciais fracas são facilmente quebradas.

Como ferramentas de automação (Medusa) aceleram ataques.

A importância de aplicar boas práticas de segurança para evitar que ambientes reais sejam comprometidos.

Esse tipo de laboratório é excelente para consolidar conhecimentos de pentest e segurança ofensiva, sempre lembrando que deve ser feito apenas em ambientes de estudo e nunca em sistemas de produção sem autorização.

         DICAS DE SEGURANÇA:
Depois de montar esse laboratório de ataque com Kali e Metasploitable, o passo seguinte é pensar em boas práticas de segurança para ambientes reais. Aqui vai um conjunto de dicas organizadas:

🔐 Senhas e Autenticação

Use senhas fortes e únicas (mistura de letras maiúsculas/minúsculas, números e símbolos).

Evite credenciais padrão como admin:admin ou msfadmin:msfadmin.

Ative autenticação multifator (MFA) sempre que possível.

Troque senhas periodicamente e nunca reutilize em diferentes sistemas.

🛡️ Serviços e Portas

Desative serviços desnecessários (ex.: FTP aberto sem uso).

Restrinja portas expostas apenas ao que for essencial.

Utilize firewalls para controlar acessos externos.

Monitore constantemente quais serviços estão rodando e suas versões.

📊 Monitoramento e Logs

Configure alertas de tentativas de login repetidas (proteção contra brute force).

Analise logs regularmente para identificar acessos suspeitos.

Use ferramentas de IDS/IPS (Intrusion Detection/Prevention Systems) para detectar ataques em tempo real.

🛠️ Atualizações e Patches

Mantenha sistemas e aplicações sempre atualizados.

Aplique patches de segurança assim que forem liberados.

Evite usar softwares descontinuados ou sem suporte.

🌐 Segurança em Aplicações Web
Implemente limite de tentativas de login (ex.: bloquear após 5 erros).

Utilize CAPTCHA em formulários de login.

Armazene senhas com hash seguro (bcrypt, Argon2).

Faça testes de penetração periódicos para identificar vulnerabilidades.

🧑‍💻 Boas Práticas de Usuário
Nunca execute comandos ou ferramentas sem entender o impacto.

Trabalhe sempre em ambientes isolados (máquinas virtuais, laboratórios).

Faça backup regular dos dados importantes.

Eduque usuários e equipes sobre riscos de phishing e engenharia social.

