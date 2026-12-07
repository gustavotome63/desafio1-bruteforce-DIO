# Simulação de ataque Brute Force de Senhas usando Medusa e Kali Linux

## 1. INTRODUÇÃO
Esse projeto é uma simulação de um ataque brute force de senhas com Medusa e Kali Linux para o primeiro desafio de projeto do curso de "Cibersegurança - Do Zero à Prática" na DIO.
Disclaimer: Todos os procedimentos foram feitos em ambientes controlados (maquinas virtuais) e usando ferramentas próprias para a simulação, todas as etapas foram apenas para fins educacionais.

## 2. FERRAMENTAS UTILIZADAS
Oracle VirtualBox para criação de máquinas virtuais que possibilitaram o ambiente seguro e controlado para a confecção deste projeto.
Kali Linux foi o sistema operacional utilizado na máquina virtual para conseguir acesso à ferramenta Medusa.
Medusa foi o software que já vem instalado no Kali Linux, esse software é o responsável por permitir a simulação de um ataque Brute Force às senhas.
Metasploitable foi o segundo sistema operacional utilzado em uma outra máquina virtual também do Oracle VirtualBox que serviu para simular uma máquina com falhas de segurança.
O protocolo testado na máquina que estava rodando o Metasploitable foi o FTP, para simular uma brecha de segurança na Rede e conseguir obter o acesso à máquina e assim rodar o Medusa.

## 3. PASSO A PASSO DA SIMULAÇÃO
Primeiramente foram feitos dois passos extras antes de iniciar a simulação de ataque propriamente dito que foi colocar ambas as máquinas (a com o kali linux e a com metasploitable) na mesma rede, e depois conseguir descobrir qual o IP da máquina que estava rodando o metasploitable, uma vez que conseguimos o IP da máquina foi-se iniciado os procedimentos para a simulação.

1º Passo: Utilizando o Kali, pingar a máquina alvo para confirmar que elas estão na mesma rede. 

![Script do ping para verificar conexão com a máquina alvo](images/ping.png)

2º Passo: fazer a enumeração da máquina alvo para ver quais portas estão abertas por meio do scan do NMap.

![Script do ping para verificar conexão com a máquina alvo](images/enumeracao.png)

3º Passo: usar o comando ftp seguindo do IP da máquina alvo para verificar se a porta aceita novas conexões e com isso tentar invadir o sistema vulnerável.

![Script do ping para verificar conexão com a máquina alvo](images/comando-ftp.png)

4º Passo: Por não ter nem o login e nem a senha para conseguir invadir, agora é feita a criação de dois arquivos, um denominado "users.txt" e outro denominado "pass.txt", esses arquivos vão conter usuários e senhas comuns para serem testadas em várias combinações diferentes pelo Medusa mais pra frente.

![Script do ping para verificar conexão com a máquina alvo](images/criando-user-e-pass.png)

5º Passo: Utilizar o comando do medusa para que ele verifique os arquivos criados e consiga fazer várias combinações de usuário e senha até descobrir qual é a correta para que possamos entrar no sistema alvo.

![Script do ping para verificar conexão com a máquina alvo](images/comando-medusa.png)

6º Passo: Com o login e senha do usuário em mãos graças ao Medusa, agora voltamos a utilizar o comando ftp juntamente com o IP da máquina alvo para que ela peça o login e senha, basta agora escrever a combinação que o medusa retornou como sucesso e entrar com êxito na máquina alvo.

![Script do ping para verificar conexão com a máquina alvo](images/comando-ftp.png)

## 4. ANÁLISE E MITIGAÇÃO
O método Brute Force de Senhas com a ferramenta Medusa pode ser um método simples de ser utilizado, no entanto, ele se mostra bastante eficaz quando um sistema não possui atualizações periódicas de segurança, utiliza métodos de rede com vulnerabilidades e tem uma fraca política de senhas entre os usuários que usufruem do sistema atacado. 
Nesses casos, a equipe responsável pela cibersegurança desses sistemas pode contar com várias formas de se proteger de ataques como este que foi simulado. Uma forma bastante eficaz e simples, que por ser simples pode ser passada para todos os usuários e com isso formar uma camada a mais de segurança, é a política de senhas fortes, não se deve permitir que os usuários continuem usando as senhas padrões do sistema ou senhas conhecidas por serem as mais usadas no mundo todo, como o proprio nome seguido de 123, entre outras deste mesmo calibre. Outro método que ajuda bastante contra esta forma de tentar invadir os sistemas por meios de várias tentativas é o bloqueio Fail2Ban, que são ferramentas utilizadas para limitar o número de tentativas que cada usuário pode fazer para solicitar seu login, desta forma, o medusa não irá conseguir testar todas as combinações possíveis ate chegar no resultado desejado.
E um ponto importante é que o mais seguro é sempre usar mais de um método de segurança e mesclar eles entre si, com isso, é gerada várias camadas de segurança que pode ajudar a equipe a ganhar tempo até conseguir expulsar o invasor, ou fazer o próprio invasor desistir devido ao excesso de trabalho que ele terá até conseguir invadir.
