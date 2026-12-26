<p align="center">
  <img src="assets/brasa.svg" alt="" width="96">
</p>

<h1 align="center">ForjaMestre</h1>

<p align="center">
  Orquestrador <b>local</b> de agentes de IA que constrói e mantém apps a partir de pedidos.<br>
  Você pede, os agentes planejam, constroem, testam e revisam; você só é chamado no final.
</p>

<p align="center">
  <a href="https://github.com/vinicim002/forjamestre-releases/releases/latest/download/ForjaMestre-Setup.exe"><img alt="Baixar o ForjaMestre" src="https://img.shields.io/github/v/release/vinicim002/forjamestre-releases?label=baixar&style=for-the-badge&color=D7261E&logo=windows&logoColor=white"></a>
  &nbsp;
  <img alt="Windows 10 e 11 com WSL" src="https://img.shields.io/badge/Windows-10%20e%2011%20%2B%20WSL-16110F?style=for-the-badge">
</p>

<p align="center"><sub>O botão baixa o instalador na hora (sempre a versão mais recente).<br>
Este repositório guarda <b>só os instaladores</b>. O código não fica aqui.</sub></p>

<p align="center">
  <img src="assets/painel.png" alt="Início do ForjaMestre: caixa para fazer um pedido, o que precisa de você e o que está em andamento" width="900">
</p>

---

## O que é

O ForjaMestre roda no seu computador e coordena agentes de IA (sessões do Claude Code) que trabalham nos seus
projetos. Você escreve um pedido ("criar a busca de produtos por nome com filtros"), e ele:

- escreve a especificação e o plano, e divide o pedido em tarefas;
- põe cada agente para trabalhar numa branch própria (back-end, front-end, infra, documentação);
- roda os testes, o build e o lint do projeto e manda os agentes revisores (testes, qualidade, segurança e
  arquitetura) conferirem com evidência;
- deixa tudo pronto numa branch, esperando você clicar em **Publicar**.

Aprovação humana só para o que não tem volta: deploy em produção, migração destrutiva, ações com custo, segredos e
reescrita de histórico. O resto ele decide sozinho e registra o porquê.

## O que você precisa

| | |
|---|---|
| Sistema | Windows 10 ou 11 com o **WSL 2** (Ubuntu) |
| Motor | O motor do ForjaMestre instalado no WSL (por enquanto, só para quem tem acesso ao código) |
| Ferramentas no WSL | Node.js 26, pnpm, Git e o **Claude Code** logado na sua assinatura; o `gh` logado, para o GitHub |

## Instalar

1. Clique em **baixar** lá em cima e rode o `ForjaMestre-Setup.exe`. Não precisa de administrador.
2. Abra o **ForjaMestre** pelo menu Iniciar. Ele liga o motor dentro do WSL e mostra o painel.

Se o motor estiver em outra pasta, defina `FORJA_PASTA_MOTOR` (padrão: `~/projetos/forjamestre/forjamestre-backend`,
dentro do WSL) e, se usar outra distribuição, `FORJA_WSL_DISTRO`.

## No dia a dia

- Fechar a janela só a esconde: o ForjaMestre fica perto do relógio. Clique no ícone para abrir; **Sair** fecha o app
  (o motor segue no ar, terminando o que estava fazendo). Abrir de novo pelo atalho traz a mesma janela.
- `Ctrl+K` abre a paleta de comandos.

## Atualizar

No painel, **Configurações** › **Procurar atualização** › **Atualizar agora**. O app baixa o instalador desta página,
confere o arquivo (tamanho e SHA-256), fecha, instala e abre de novo. Seus projetos e pedidos ficam no motor e não
são tocados.

## Desinstalar

Configurações do Windows › Aplicativos › ForjaMestre › Desinstalar. O motor e os dados no WSL continuam lá.

---

<p align="center"><sub>© 2026 Vinicius Vila Nova e equipe V2N. Todos os direitos reservados.</sub></p>
