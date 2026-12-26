# Plataforma West — Demo

Plataforma de ensino gamificada feita para uma escola de inglês real
(West English School, Paraguaçu Paulista/SP), em troca de aulas de inglês.
Esta é a **versão de demonstração** para portfólio: roda inteira no navegador,
com dados de exemplo e áudios de teste — nenhum dado real de aluno ou professor.

## O que tem aqui

- **Área do aluno** — login de demonstração, XP, sequência de dias (streak),
  meta semanal, broches (badges) e avisos da escola
- **Practice** — atividades de gramática, vocabulário e leitura com correção
  na hora e explicação de cada resposta
- **Adventures** — atividades temáticas criadas pelo professor, com capa,
  vídeo, perguntas com áudio/imagem e broches de participação e de estrelas
- **Painel do professor** — criar/editar atividades, pré-visualizar como aluno
  e publicar
- **Secretaria** — cadastro de alunos com login e senha gerados, turmas,
  foto com autorização de imagem
- **Jogos educativos** (pasta `jogos/`) — match-3 da escola, jogo da memória,
  "Ouça e Toque", personagem personalizável ("Meu bonequinho"), skins do
  mascote Wester e ranking da turma

## Tecnologias

- HTML, CSS e JavaScript puro (sem framework)
- Áudio com a voz do navegador (Web Speech API) e efeitos com Web Audio
- Mídias grandes extraídas para a pasta `assets/` para a página abrir leve
- Pensado para celular primeiro (a maioria dos alunos acessa pelo telefone)

## Como rodar

Abra o `index.html` no navegador — ou, com o GitHub Pages ligado, acesse o
endereço do repositório. Na tela de login, use o botão
**"Preencher aluno de exemplo"** para entrar como aluno de demonstração.
Os painéis de professor e secretaria também são navegáveis na demo.

> ⚠️ É uma demonstração: nada é salvo em servidor. As ações mudam só a página
> aberta, os alunos/professores são fictícios e os áudios são de teste.
> A versão real da escola terá login de verdade e banco de dados.

## O que eu aprendi

- Organizar um sistema com vários perfis (aluno, professor, secretaria, admin)
  em JavaScript puro, com estado e renderização próprios
- Gamificação na prática: XP, streak, broches por desempenho e ranking
- Cuidar de peso de página: mídia embutida em base64 deixa o HTML gigante;
  extrair para arquivos e carregar sob demanda faz diferença no celular
- Pensar em privacidade desde o desenho: guardar o mínimo de dados do aluno
  (nome/apelido e turma) e foto só com autorização assinada
