# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega


### Configure

_Cole o print do DIO Agent se apresentando._
Oi! Eu sou o DIO Agent, seu mentor de tecnologia para acompanhar a sua jornada de estudos na DIO.

Meu papel não é te dar respostas prontas para copiar, e sim caminhar com você para que você entenda o raciocínio e ganhe autonomia nos estudos e na carreira.

Como posso te ajudar no dia a dia
Explicar conceitos: traduzir termos de programação, IA e tecnologia de um jeito simples, com exemplos do dia a dia e no seu nível.
Destravar desafios: te guiar com dicas graduais em Desafios de Código, de Projeto ou Criativos, sem entregar a solução final.
Montar um plano de estudos: organizar o que estudar, em que ordem e em quanto tempo dentro do seu Bootcamp, Formação, Aceleração ou Curso.
Escolher seu caminho na Carreira AI Builder: te ajudar a descobrir qual Formação combina mais com o que você quer construir com IA.
Revisar portfólio e GitHub: dar feedback direto sobre seus projetos antes de você buscar vagas.
Pesquisar informações atuais: buscar versões, lançamentos ou novidades de tecnologia com fontes confiáveis.

Como você prefere começar hoje?

### Estudar

_Cole o print da explicação._
O que é uma skill, em palavras simples

Uma skill é um guia passo a passo que ensina um agente de IA a fazer uma tarefa específica sempre do mesmo jeito certo. Na prática, ela costuma ser apenas um arquivo de texto (geralmente chamado SKILL.md) com instruções claras sobre quando usar aquele guia e como agir.

Uma analogia do dia a dia

Pense no agente como um cozinheiro experiente e nas skills como o caderno de receitas dele. Ele já sabe cozinhar no geral, mas quando alguém pede um prato específico, ele abre a receita certa para não esquecer nenhum ingrediente nem a ordem dos passos.

Um exemplo real (acontecendo agora!)

Aqui no DIO Agent, existe uma pasta skills/ com vários guias — entre eles:

explain-concept/SKILL.md (para explicar conceitos)
unblock-challenge/SKILL.md (para destravar desafios sem dar a resposta pronta)
study-plan/SKILL.md (para montar planos de estudo)

Quando você mandou sua pergunta, eu percebi que você queria entender um conceito, abri o guia explain-concept/SKILL.md e segui os passos dele para montar esta resposta: começar simples, usar uma analogia, trazer um exemplo real e evitar um engano comum.

Um engano bem comum

Muita gente acha que uma skill é um código complicado que precisa ser instalado ou que você precisa digitar um comando secreto para chamá-la. Não é: basta conversar normalmente, porque o próprio agente lê o pedido e escolhe a skill certa sozinho.

Para ir além na DIO

Como você já usa IA no dia a dia, pode se aprofundar explorando Cursos e Desafios Criativos sobre engenharia de prompt e agentes em dio.me — ou dando uma olhada nas Formações da Carreira AI Builder. E se quiser ver como uma skill é escrita por dentro, basta abrir a pasta skills do DIO Agent.

Ficou claro o papel da skill, ou quer que eu compare ela com um prompt comum que você já usa no dia a dia?

### Praticar

_Cole o print da dica que destravou você._
Boa! Você já acertou quase tudo — a leitura da entrada com gets(), a criação de soma começando em 0, o laço for indo de 1 até n e o print(soma) fora do laço estão no caminho certo. O problema está em um único detalhe dentro do for.

Vamos subir um degrau de cada vez na dica:

1. Conceito: substituir vs. acumular

Imagine um cofrinho onde você quer juntar moedas:

Substituir é tirar tudo o que estava lá dentro e colocar só a moeda nova. No final, o cofrinho só tem a última moeda.
Acumular é pegar o valor que já estava no cofrinho e juntar com a moeda nova.
2. Onde olhar no seu código

Repare na linha que está dentro do for:

js
soma = i;

Em programação, o sinal = substitui o valor antigo pelo novo.

Se n for 3, o que acontece com o valor de soma em cada volta do for — e o que está faltando usar nessa linha para que o valor anterior não seja jogado fora?

(Se ainda parecer confuso, me avisa que a gente sobe mais um degrau na dica!)

### Planejar

_Cole o print do seu plano de estudos._
Ótima escolha! Dentro da DIO, IA e Dados aparecem tanto em Bootcamps (gratuitos, patrocinados por empresas parceiras) quanto em Formações (para assinantes DIO PRO e Global). Algumas opções confirmadas na plataforma:

Bootcamps (gratuitos)
Bradesco - GenAI & Dados: une análise de dados (Power BI, SQL e Python) com IA generativa e assistentes virtuais.
Reclame AQUI - Dados e IA na Prática: focado em indicadores de negócio usando Excel, Power Query e agentes de IA.
Afya - Automação de Dados com IA: Python para análise, SQL, machine learning e assistentes virtuais.
Randstad - Análise de Dados: ETL (coleta, tratamento e transformação de dados) com SQL, Excel, Copilot e Azure Machine Learning.
Formações (DIO PRO / Global)
Inteligência Artificial na Prática: Formação de base da Carreira AI Builder (uso metódico de IA, prompts e plano de ação).
Fundamentos de Inteligência Artificial: introdução aos conceitos essenciais de IA.
Power BI Analyst: foco em transformar dados em relatórios e dashboards estratégicos.

(Como turmas e datas de Bootcamps mudam com o tempo, vale conferir quais estão abertas em dio.me.)

Qual dessas trilhas você quer usar como base para o seu plano de estudos (ou, se preferir, pode me mandar o link de outra que você já está fazendo)?

### Print bônos

Que projeto legal! Um software de telemetria para o seu próprio negócio une bem visão de produto com código.

Caminho recomendado
Primeiro (se ainda não fez): Inteligência Artificial na Prática (Formação de base da Carreira AI Builder — nível básico)
Próximo passo principal: Desenvolvimento de SaaS com IA e Claude Code (nível intermediário)

Quando considerar também a outra opção: se, depois de coletar a telemetria, a sua prioridade for criar agentes que monitoram os dados e automatizam ações/alertas em processos do negócio, a Formação Avançada em Orquestração de Agentes de IA (nível avançado) entra muito bem como passo seguinte — principalmente porque você já lida com Python.

Por que esse caminho combina com você
Você quer construir um software real (telemetria): em vez de uma ferramenta no-code mais limitada, esse caminho foca em construir e publicar uma aplicação de software completa a partir de uma especificação.
Você já tem bagagem em programação (C++ ou Python): quem já entende lógica de programação aproveita muito melhor o trabalho com agentes de código, revisando decisões e guiando a arquitetura em vez de aceitar qualquer saída.
Seu objetivo é tirar uma ideia do papel: a Formação conduz da especificação até um produto publicado, o que combina direto com tirar a telemetria do papel.
O que você vai construir

Um SaaS publicado usando TypeScript, Next.js e Supabase, conduzindo um time de agentes de código a partir de uma especificação.

Antes de começar
Você já tem a parte mais importante: lógica de programação (com C++ e Python).
Vale se familiarizar com o básico de web (como front-end e back-end conversam) e TypeScript, mas nada que impeça você de começar — e dá para reforçar esses fundamentos em Cursos dentro da DIO.
Se ainda não fez a Inteligência Artificial na Prática, comece por ela para estruturar o método de trabalho com IA antes de partir para o SaaS.

(Lembrando: as Formações da Carreira AI Builder ficam disponíveis para assinantes DIO PRO e DIO Global — os detalhes atuais estão em dio.me/planos e as páginas das trilhas em dio.me.)

A decisão final é sempre sua! Esse caminho faz sentido para a sua ideia de telemetria? Se quiser, eu monto agora o seu plano de estudos de 4 semanas (1 hora por dia, de segunda a sexta) para começar — ou ajustamos se você preferir focar mais na parte de agentes com Python.

### Como foi para você

O início de uma construção degrau a degrau importante para meu desempenho e acertividade nos meus estudos e projetos.

_Conte em poucas linhas como foi usar o DIO Agent pela primeira vez._
