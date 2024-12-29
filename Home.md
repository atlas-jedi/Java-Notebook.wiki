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

