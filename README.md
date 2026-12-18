# Ataques de força bruta em FTP e formulário web (DVWA) e password spraying em SMB.

<h2>Repositório contendo anotações e telas de capturas da simulação de ataques de força bruta e Password spraying.</h2>
<br>
<br>
Depois de configurar a VM com a imagem do Metasploitable 2, loguei com o usuário padrão e verifiquei qual o IP:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_19-48-33.png">
<br>
<br>
Rodei o Nmap com o IP do alvo e as portas dos serviços mais conhecidos:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_19-55-27.png">
<br>
<br>
Criando as wordlists de usuários e senhas:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_20-16-42.png">
<br>
<br>
Rodando o Medusa no IP da VM e usando as wordlists de usuários e senhas para um ataque de força bruta no serviço de FTP que encontrei ativo na VM:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_20-21-05.png">
<br>
<br>
Rodando o Medusa para simular um ataque de força bruta em um formulário de login web:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_20-40-37.png">
<br>
<br>
Rodando o enum4linux para listar os usuários da VM:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_20-51-31.png">
<br>
<br>
Criando wordlists com os usuários reais achados através do enum4linux e senhas comuns:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_21-18-34.png">
<br>
<br>
Rodando o Medusa no IP da VM e usando as wordlists de usuários e senhas para um ataque de força bruta no serviço de SMB:
<img src="https://github.com/dedaloaraujo/Brute_force-FTP-Web-SMB/blob/main/images/Screenshot_2026-12-17_21-26-15.png">
<br>
<br>
