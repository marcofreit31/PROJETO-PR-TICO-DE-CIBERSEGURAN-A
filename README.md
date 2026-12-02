# PROJETO-PR-TICO-DE-CIBERSEGURAN-A
Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Plataforma: Digital Innovation One (DIO)  
Área: Segurança da Informação e Cibersegurança  
Projeto: Auditoria de credenciais em ambiente controlado  
Ferramentas: Kali Linux, Medusa, VirtualBox e Metasploitable 2

# 1. Introdução

A segurança da informação é um dos pilares fundamentais da infraestrutura tecnológica das organizações. Com o aumento das ameaças digitais, torna-se necessário compreender como os atacantes exploram vulnerabilidades para obter acesso não autorizado a sistemas e serviços.

Entre as técnicas utilizadas está o ataque de força bruta (*Brute Force*), que consiste em realizar diversas tentativas de autenticação utilizando combinações de usuários e senhas até encontrar credenciais válidas.

Este projeto tem como objetivo demonstrar, em ambiente virtual controlado, como funcionam os ataques de força bruta contra diferentes serviços, utilizando o Kali Linux e a ferramenta Medusa.

Além da simulação dos ataques, serão analisadas as vulnerabilidades encontradas e apresentadas recomendações para reduzir os riscos de comprometimento dos sistemas.

# 2. Objetivos

# 2.1 Objetivo geral

Compreender e demonstrar o funcionamento dos ataques de força bruta em diferentes serviços de rede, desenvolvendo conhecimentos práticos sobre auditoria de segurança, identificação de vulnerabilidades e mecanismos de proteção.

# 2.2 Objetivos específicos

- Configurar um laboratório virtual utilizando VirtualBox.
- Conhecer o funcionamento do Kali Linux e da ferramenta Medusa.
- Simular ataques de força bruta contra serviços FTP.
- Compreender a automação de tentativas de autenticação em aplicações web.
- Estudar ataques de Password Spraying contra serviços SMB.
- Identificar possíveis falhas na política de autenticação.
- Propor medidas preventivas e corretivas.
- Documentar os procedimentos e resultados obtidos.

# 3. Fundamentação teórica

# 3.1 Ataque de força bruta (Brute Force)

O ataque de força bruta é uma técnica utilizada para descobrir credenciais por meio de tentativas sistemáticas de autenticação.

O atacante utiliza listas de usuários e senhas para testar diferentes combinações até encontrar uma correspondência válida.

A eficácia dessa técnica depende de fatores como:
- Complexidade das senhas.
- Tamanho da lista de tentativas.
- Existência de mecanismos de bloqueio.
- Limitação de tentativas de autenticação.
- Monitoramento dos eventos de segurança.

# 3.2 Password Spraying

O Password Spraying é uma variação dos ataques de força bruta.

Diferentemente do método tradicional, que testa diversas senhas para um mesmo usuário, essa técnica utiliza uma ou poucas senhas comuns contra vários usuários.

O objetivo é reduzir a possibilidade de bloqueio das contas e identificar credenciais vulneráveis.

# 3.3 A ferramenta Medusa

O Medusa é uma ferramenta de auditoria de segurança utilizada para testar a resistência de mecanismos de autenticação em diferentes serviços de rede.

Entre suas características estão:
- Execução automatizada de tentativas de autenticação.
- Suporte a diferentes protocolos.
- Utilização de listas de usuários e senhas.
- Execução de testes paralelos.
- Identificação de credenciais válidas em ambientes autorizados.

A ferramenta é utilizada por profissionais de segurança para avaliar a resistência dos mecanismos de autenticação.

# 4. Ambiente de laboratório

Para a execução dos testes, será utilizado um ambiente virtual isolado, evitando qualquer impacto sobre redes ou sistemas externos.

# 4.1 Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| VirtualBox | Virtualização dos sistemas |
| Kali Linux | Sistema operacional para auditoria |
| Medusa | Testes de autenticação |
| Metasploitable 2 | Máquina virtual vulnerável |
| DVWA | Aplicação web vulnerável |
| Wordlists | Listas de usuários e senhas |

# 4.2 Topologia do laboratório

O ambiente será composto por duas máquinas virtuais:

Máquina 1 – Kali Linux**
- Sistema utilizado para executar os testes.
- Ferramenta Medusa instalada.
- Utilização de listas de usuários e senhas.

Máquina 2 – Metasploitable 2**
- Sistema vulnerável utilizado como alvo.
- Serviços FTP e SMB disponíveis para avaliação.
- Aplicação DVWA para testes de autenticação web.

A comunicação entre as máquinas será realizada por meio de uma rede Host-only do VirtualBox.

Exemplo de endereçamento:

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

*Os endereços são exemplos e deverão ser substituídos pelos endereços efetivamente utilizados no laboratório.*

# 5. Desenvolvimento dos testes práticos

# 5.1 Preparação do ambiente

Inicialmente, será realizada a configuração das máquinas virtuais no VirtualBox.

Procedimentos:

1. Instalar e configurar o Kali Linux.
2. Importar a máquina virtual Metasploitable 2.
3. Configurar as duas máquinas na mesma rede Host-only.
4. Identificar os endereços IP.
5. Verificar a comunicação entre os sistemas.
6. Identificar os serviços disponíveis no alvo.

Exemplo de verificação de conectividade:

```bash
ping 192.168.56.102
```

Para identificar os serviços disponíveis:

```bash
nmap -sV 192.168.56.102
```

# 5.2 Teste de força bruta no serviço FTP

O FTP é um protocolo utilizado para transferência de arquivos entre computadores.

Quando configurado sem proteção adequada, pode permitir tentativas repetidas de autenticação, tornando-se um possível alvo de ataques de força bruta.

Para realizar a auditoria, será utilizada uma lista simples de senhas criada exclusivamente para o laboratório.

Exemplo de arquivo:

```bash
nano senhas.txt
```

Conteúdo:

```text
123456
admin
password
msfadmin
12345678
```

Exemplo de execução do Medusa:

```bash
medusa -h 192.168.56.102 -u msfadmin -P senhas.txt -M ftp
```

O comando utiliza:
- `-h`: endereço IP do alvo.
- `-u`: usuário utilizado no teste.
- `-P`: arquivo contendo as senhas.
- `-M`: módulo correspondente ao serviço FTP.

O objetivo é verificar se uma senha fraca permite autenticação no serviço.

Resultado esperado:identificar se existem credenciais vulneráveis e avaliar a resistência do serviço FTP a tentativas automatizadas.

# 5.3 Automação de tentativas em formulário web – DVWA

A DVWA (Damn Vulnerable Web Application) é uma aplicação desenvolvida para fins educacionais, permitindo estudar vulnerabilidades comuns em aplicações web.

Neste cenário, será analisado o mecanismo de autenticação da aplicação.

Procedimentos:

1. Acessar a aplicação DVWA pelo navegador.
2. Identificar o formulário de autenticação.
3. Verificar o comportamento do sistema diante de credenciais inválidas.
4. Avaliar a existência de limitação de tentativas.
5. Observar possíveis mecanismos de proteção contra automação.

Endereço ilustrativo:

```text
http://192.168.56.102/dvwa/
```

A realização dos testes deverá considerar o nível de segurança configurado na aplicação e os mecanismos de autenticação disponíveis.

Caso seja utilizada automação com Medusa, deverá ser selecionado um módulo compatível com o formulário identificado, verificando previamente sua sintaxe e os parâmetros exigidos.

**Objetivo:** demonstrar como aplicações web podem ser comprometidas quando não possuem mecanismos adequados de proteção contra tentativas automatizadas de autenticação.

# 5.4 Password Spraying em SMB

O SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

A existência de contas com senhas fracas pode representar um risco para a infraestrutura.

Neste cenário, será estudada a enumeração de usuários e a possibilidade de identificar contas vulneráveis.

Exemplo de enumeração:

```bash
enum4linux -U 192.168.56.102
```

Após a identificação dos usuários, será possível compreender como funciona o Password Spraying.

A técnica consiste em testar uma senha previamente selecionada contra diferentes usuários, em vez de realizar inúmeras tentativas contra uma única conta.

O módulo SMBNT do Medusa pode ser utilizado para testes autorizados:

```bash
medusa -h 192.168.56.102 -U usuarios.txt -p senha_teste -M smbnt
```

Nesse comando:

- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo usuários.
- `-p`: senha utilizada no teste.
- `-M smbnt`: módulo de autenticação SMB NT.

**Objetivo:** avaliar a resistência das contas de usuários contra tentativas de autenticação baseadas em senhas comuns.

# 6. Análise dos riscos identificados

Os cenários estudados demonstram que a utilização de senhas fracas e a ausência de mecanismos de proteção podem facilitar o comprometimento de sistemas.

Entre os principais riscos estão:

- Acesso não autorizado a serviços de rede.
- Comprometimento de contas de usuários.
- Exposição de arquivos e informações.
- Movimentação lateral dentro da infraestrutura.
- Possibilidade de comprometimento de outros sistemas.
- Aumento da superfície de ataque da organização.

Um aspecto importante é que a segurança não depende exclusivamente da complexidade das senhas. Também é necessário implementar mecanismos de monitoramento, controle de acesso e proteção contra tentativas automatizadas.

# 7. Medidas de prevenção e mitigação

Com base nos cenários estudados, são recomendadas as seguintes medidas:

**7.1 Política de senhas**
- Exigir senhas fortes e exclusivas.
- Evitar senhas previsíveis e combinações comuns.
- Utilizar gerenciadores de senhas.
- Impedir a reutilização de senhas comprometidas.

**7.2 Controle de tentativas de autenticação**
- Implementar limitação de tentativas.
- Utilizar bloqueios temporários ou mecanismos progressivos de proteção.
- Monitorar tentativas repetidas de autenticação.
- Implementar mecanismos de detecção de Password Spraying.

**7.3 Autenticação multifator (MFA)**

Implementar autenticação multifator para adicionar uma camada de segurança, dificultando o acesso indevido mesmo quando uma senha é descoberta.

**7.4 Proteção dos serviços de rede**
- Desabilitar serviços desnecessários.
- Restringir o acesso ao FTP e SMB.
- Utilizar protocolos seguros.
- Segmentar a rede.
- Manter sistemas atualizados.

**7.5 Monitoramento e auditoria**

Utilizar ferramentas de monitoramento e análise de logs para identificar comportamentos suspeitos, tentativas repetidas de autenticação e possíveis comprometimentos de contas.

# 8. Evidências e documentação

Durante a execução do projeto, deverão ser registradas evidências que comprovem as atividades realizadas.

As evidências recomendadas são:

1. Configuração das máquinas virtuais no VirtualBox.
2. Configuração da rede Host-only.
3. Comunicação entre Kali Linux e Metasploitable 2.
4. Identificação dos serviços disponíveis.
5. Criação das wordlists.
6. Execução dos testes com Medusa.
7. Enumeração de usuários SMB.
8. Testes de autenticação na DVWA.
9. Resultados obtidos e análise das vulnerabilidades.

As capturas de tela deverão apresentar informações relevantes, preservando a organização e a clareza da documentação.

# 9. Conclusão

A realização deste projeto permite compreender, de maneira prática, como funcionam os ataques de força bruta e Password Spraying contra diferentes serviços de rede.

A utilização do Kali Linux e da ferramenta Medusa demonstra como ferramentas de auditoria podem auxiliar profissionais de segurança na identificação de fragilidades nos mecanismos de autenticação.

Os cenários envolvendo FTP, aplicações web e SMB evidenciam a importância de políticas de senhas adequadas, limitação de tentativas, autenticação multifator e monitoramento contínuo.

Mais do que conhecer ferramentas de ataque, o profissional de cibersegurança precisa compreender o funcionamento das vulnerabilidades, identificar os riscos envolvidos e propor medidas capazes de fortalecer a infraestrutura tecnológica.

Portanto, o projeto contribui para o desenvolvimento de conhecimentos fundamentais em auditoria de segurança, análise de vulnerabilidades e defesa de ambientes computacionais.

# 10. Referências

- Kali Linux – https://www.kali.org/
- Medusa – https://github.com/jmk-foofus/medusa
- Metasploitable 2 – https://docs.rapid7.com/metasploit/metasploitable-2/
- DVWA – https://github.com/digininja/DVWA
- OWASP – https://owasp.org/
- NIST – https://www.nist.gov/cybersecurity

---

**Observação:** Todos os testes descritos neste projeto devem ser realizados exclusivamente em ambientes próprios, isolados e autorizados. Os resultados e as evidências deverão ser preenchidos conforme a execução efetiva das atividades, sem apresentar resultados hipotéticos como testes concluídos.
