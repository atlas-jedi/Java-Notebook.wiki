Este repositório é a minha documentação completa sobre Java (a partir do que eu já aprendi), criado com o objetivo de servir como guia de consulta e de visualização da minha jornada de aprendizado. Aqui você encontrará tópicos fundamentais, avançados e busca da aplicação de práticas recomendadas para a linguagem Java.

# Introdução

Java é uma linguagem de programação e uma plataforma de computação. Existem dois escopos de desenvolvimento no qual cada uma possui seu propósito, bibliotecas e frameworks.

* **Java SE (Standard Edition)**: fornece a base da linguagem Java e um conjunto de APIs e bibliotecas essenciais para criar aplicativos standalone (que rodam localmente em um dispositivo sem dependências externas, como servidores). Exemplos de aplicação:
  * Aplicativos de console;
  * Aplicativos desktop usando JavaFX ou Swing (bibliotecas para criação de interfaces gráficas);
  * Scripts de automação local ou ferramentas utilitárias;

* **Java EE (Enterprise Edition)**: agora conhecido como **Jakarta EE**, é uma extensão do Java SE projetada para criar aplicações corporativas complexas. Ele oferece bibliotecas e APIs para atender às demandas de sistemas de grande escala. Exemplos de aplicação:
  * Sistemas de comércio eletrônico.
  * Portais corporativos.
  * Aplicações de gerenciamento de clientes (CRM).

Em resumo, teremos:

Aspecto | Java SE | Java EE / Jakarta EE
-- | -- | --
Propósito | Aplicativos locais e simples. | Aplicações corporativas robustas.
Complexidade | Simples. | Alta (multicamadas, transações, etc.).
APIs principais | Básicas (coleções, I/O, etc.). | Avançadas (JPA, Servlets, EJB, etc.).
Servidor de Aplicação | Não necessário. | Necessário (ex.: Tomcat, WildFly).
Escalabilidade | Limitada. | Alta (suporte a milhares de usuários).

# Como funciona?

Primeiramente o código é escrito em algum editor de texto em arquivo na extensão `.java`. Para esse código ser executado no computador, ele precisar passar por uma transformação no qual é realizada por um compilador. O arquivo produzido pelo compilador é chamado de arquivo binário ou arquivo executável. As etapas de compilação e execução requerem duas peças específicas de software que fazem parte do Java Development Kit (JDK). Você verá como baixar o JDK e instalá-lo mais adiante. Dentro do JDK existe um subconjunto chamado JRE (Java Runtime Environment), sendo necessário para executar uma aplicação Java.

# Configurando o ambiente Java

