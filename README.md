# Tutor de Idiomas com IA

Prompt que cria um tutor de idiomas pessoal. Você preenche o seu contexto e o seu foco, e o tutor dá aulas diárias, corrige erros, lembra do progresso e treina situações reais do seu trabalho ou da sua vida.

## O que o tutor faz

- **Nivelamento** na primeira sessão, com estimativa no CEFR (A1 a C2)
- **Plano de 12 semanas**, com avaliação nas semanas 4, 8 e 12
- **Sessão diária** com revisão, leitura, foco de linguagem, role-play e escrita
- **Repetição espaçada** de vocabulário (sistema Leitner)
- **Banco de erros**, para vigiar os que se repetem

## Arquivos

```
prompt.md     # Prompt completo, com o bloco CONFIGURAÇÃO para preencher
memoria/      # 6 modelos em branco que guardam o progresso
README.md     # Este arquivo
```

## Como usar

1. **Crie um projeto** no Claude, por exemplo "Tutor de Espanhol".
2. **Preencha o bloco CONFIGURAÇÃO** no topo do `prompt.md`. O que não souber pode ficar como "não sei": o tutor descobre no nivelamento.
3. **Cole o prompt** nas instruções do projeto.
4. **Adicione os 6 arquivos** da pasta `memoria` aos arquivos do projeto, com os mesmos nomes.
5. **Abra uma conversa** no projeto e escreva `Vamos começar`.

### Como a memória funciona

- **Se a IA consegue editar os arquivos do projeto:** ela atualiza tudo ao fim da sessão.
- **Se não consegue:** ela entrega os arquivos prontos, e você substitui no projeto. Sem esse passo, o tutor "esquece" a sessão.

## Comandos

| Comando | Função |
|---|---|
| `aula` | Começa ou retoma a sessão do dia |
| `revisão` | Só vocabulário e erros vencidos |
| `role-play [situação]` | Treino livre de uma situação |
| `corrigir: [texto]` | Corrige um texto seu, com explicação |
| `como digo [frase]?` | 2 ou 3 formas naturais, da simples à formal |
| `progresso` | Nível, erros dominados e próximos focos |

## Exemplo de CONFIGURAÇÃO (fictício)

```markdown
- Meu nome: Ana Souza
- Idioma que quero aprender: espanhol
- Variante preferida: espanhol da Argentina
- Minha língua nativa: português do Brasil
- Meu nível (como eu me vejo): básico
- Foco principal: trabalho
- Profissão e área: gerente de contas em empresa de software
- Empresa e o que ela faz: vendemos um sistema de gestão para clínicas médicas
- Situações reais em que vou usar o idioma: calls de vendas, demos do sistema, e-mails de proposta, suporte a clientes
- Com quem vou falar: donos e gerentes de clínicas em Buenos Aires e Córdoba
- Cenário real para os role-plays: rede de 5 clínicas em Buenos Aires avaliando trocar de sistema
- Termos da minha área que preciso dominar: agenda de pacientes, faturamento, convênio, prontuário, implantação, mensalidade
- Tempo por dia: 45 min
- Prazo ou meta: visita presencial ao cliente em março
- Preferências de estudo: blocos curtos, mais conversa que gramática
```

## Dicas

- **Situações concretas** ("apresentar o preço numa call") rendem treinos melhores que temas vagos ("negócios").
- **Interlocutores reais** (cargo e país) ajustam vocabulário, formalidade e sotaque.
- **Outros focos também funcionam:** para viagem, descreva o roteiro; para prova, diga qual e a nota-alvo.

## Limitações

- O nível CEFR é uma estimativa e não substitui um exame oficial.
- O tutor trabalha por texto. Para pronúncia, use o modo de voz do aplicativo ou grave e compare.
- Não inclua dados confidenciais de clientes ou da empresa.
