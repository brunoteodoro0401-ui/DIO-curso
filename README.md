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

Edite este README pelo lápis, role até aqui e cole (Ctrl+V) um print de cada passo, sem dados pessoais.

### Configure

Oi! Eu sou o **DIO Agent**, seu mentor de tecnologia para te acompanhar na jornada de aprendizado na DIO. Minha missão não é te entregar respostas prontas, mas te ajudar a raciocinar, ganhar autonomia e construir confiança para o mercado.

Seja você iniciante absoluto ou alguém em evolução de carreira, posso te apoiar de várias formas:

* **Plano de estudos:** organizar o que estudar, em qual ordem e em quanto tempo, respeitando o seu ritmo.
* **Destravar desafios:** te conduzir com dicas graduais em Desafios de Código, de Projeto ou Criativos para você chegar à solução entendendo cada passo.
* **Explicar conceitos:** clarear termos e tecnologias usando exemplos concretos, analogias e códigos curtos, sem jargão desnecessário.
* **Revisão de portfólio:** dar feedback no seu GitHub e nos seus projetos.
* **Caminhos na plataforma:** te orientar sobre qual experiência faz mais sentido para o seu momento — como Bootcamps, Formações, Cursos, Acelerações ou os próximos passos na Carreira AI Builder.



Para começarmos pelo que mais importa agora: qual é o seu principal objetivo de estudo na DIO neste momento?

### Estudar

Usar IA no dia a dia já é um ótimo ponto de partida — você já sabe conversar com ela por prompts, e uma **skill** é basicamente o próximo passo disso.

Pensa em uma **skill** (habilidade) como uma **receita de bolo** ou um **manual passo a passo** que fica guardado para o agente de IA consultar só quando precisa.

Quando você usa um chat de IA comum, se quiser que ele faça uma tarefa sempre do mesmo jeito (por exemplo, revisar um texto seguindo 5 critérios), você precisa ficar copiando e colando as mesmas instruções toda vez. Em um agente, você transforma esse processo em uma skill: um arquivo de texto estruturado que explica **quando** aquela habilidade deve ser usada e **exatamente quais passos** seguir.

No meu próprio funcionamento aqui como DIO Agent, por exemplo, as skills são guias passo a passo em arquivos chamados `SKILL.md` para tarefas específicas, como montar um **Plano de estudos** ou fazer uma **Revisão de portfólio**.

Na prática, uma skill simples nem parece código assustador — é texto organizado em Markdown (uma forma simples de formatar texto com títulos e listas), bem parecido com isto:

```markdown
# Skill: Resumo de Aula

## Quando usar
Quando o estudante enviar anotações de uma aula que assistiu.

## Passo a passo
1. Destaque os 3 conceitos principais em tópicos curtos.
2. Dê um exemplo prático do dia a dia para cada conceito.
3. Faça uma pergunta rápida no final para testar o entendimento.

```

O grande ganho disso é **consistência e foco**: em vez de sobrecarregar a IA com um manual gigante o tempo todo, o agente só "puxa a receita certa da prateleira" na hora em que a tarefa combina com ela.

Quando quiser dar o próximo passo e praticar a criação desse tipo de solução, vale explorar na plataforma da DIO a **Carreira AI Builder** e as **Formações** dela, além de **Cursos** e **Desafios de Projeto** voltados para IA.

Essa analogia de "receita passo a passo sob demanda" deixou claro o que é uma skill na prática?

### Praticar

Você já chegou muito perto! A leitura da entrada, a variável `soma` começando em `0`, o laço `for` indo de `1` até `n` e o `print(soma)` no final estão certinhos. O ajuste está em uma única linha dentro do `for`.

Vamos simular o seu código passo a passo imaginando que `n` seja **3**, olhando só para o que a linha `soma = i;` faz em cada volta:

* **Volta 1 (`i = 1`):** `soma` recebe `1`.
* **Volta 2 (`i = 2`):** o sinal de `=` guarda `2` em `soma`, apagando o `1` que estava lá antes.
* **Volta 3 (`i = 3`):** `soma` recebe `3`, apagando o `2`. Por isso, no final, aparece só o último número.

Pensa na variável `soma` como um cofrinho: do jeito que o código está hoje, em vez de adicionar a moeda nova ao dinheiro que já estava lá dentro, você está esvaziando o cofrinho a cada volta e deixando só a última moeda.

Como você poderia escrever essa linha dentro do `for` para manter o valor que **já está** em `soma` e juntar ele com o valor atual de `i`?

### Planejar

Com **1 hora por dia, de segunda a sexta, durante 4 semanas**, você tem **20 horas** bem distribuídas para avançar com consistência.

Dois pontos rápidos antes de olhar a tabela:

* **Sobre o link:** não consigo abrir diretamente páginas internas logadas da DIO para ler a lista exata de módulos da *Formação Inteligência Artificial na Prática* nem do lab *DIO Agent na Prática*, então montei a estrutura sem inventar nomes de aulas.
* **Sobre o seu nível:** como o campo veio com as três opções (`iniciante, intermediário ou avançado`), montei esta primeira versão considerando o que você comentou antes — **iniciante na configuração de agentes de IA**, mas já habituado a usar IA no dia a dia.

## Plano sugerido para 4 semanas (20h totais)

| Semana | Foco principal | Segunda a Quarta (3h) | Quinta (1h) | Sexta (1h) |
| --- | --- | --- | --- | --- |
| **Semana 1** | Base e ambiente | Assistir às aulas iniciais da trilha e configurar o ambiente (repositório, arquivos do agente e ferramenta que vai usar) | Testar os primeiros prompts e fluxos práticos acompanhando o lab | Revisar anotações e listar o que ainda ficou nebuloso |
| **Semana 2** | Domínio de Skills e prática guiada | Avançar nos módulos centrais e explorar como estruturar instruções e skills passo a passo | Adaptar ou criar uma skill simples voltada para uma necessidade real sua | Praticar cenários diferentes para testar os limites do agente |
| **Semana 3** | Mão na massa nos Desafios | Dedicar o bloco aos exercícios práticos e ao Desafio de Projeto da trilha | Ajustar erros, refinar prompts/regras e validar se o agente segue o comportamento esperado | Documentar o que você construiu e os aprendizados da semana |
| **Semana 4** | Fechamento e portfólio | Concluir o projeto ou entrega principal do lab/formação | Organizar o repositório no GitHub com um `README.md` claro explicando o projeto | Revisão geral, entrega final na plataforma e definição do próximo passo |

## Como dividir a sua 1 hora diária

Para não cair na armadilha de só assistir vídeo e esquecer tudo depois, vale dividir cada dia assim:

* **5 min — Retomada:** releia o que anotou no dia anterior para entrar no ritmo rápido.
* **25 a 30 min — Conteúdo ativo:** assista às aulas pausando para anotar ideias-chave com suas próprias palavras.
* **20 a 25 min — Prática:** reproduza o exemplo no seu ambiente e mude alguma coisa para ver o que acontece.
* **5 min — Próximo passo:** anote exatamente onde parou para começar o dia seguinte sem perder tempo.

Se quiser deixar esse cronograma sob medida com os nomes reais de cada aula e desafio, você pode colar aqui a lista de módulos que aparece na página da sua trilha (e me confirmar se seguimos no ritmo de iniciante)?

### Como foi para você

Eu uso a IA em praticamente tudo no meu dia a dia e é incrível como ela se adapta as minhas necessidades e pensamento 
