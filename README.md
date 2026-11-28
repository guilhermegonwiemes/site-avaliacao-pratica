# Persona 3 Reload — S.E.E.S. (Contrato da Sala de Veludo)

Página única interativa desenvolvida para a **Avaliação Prática** da unidade curricular **Programação de Aplicativos** do curso **Técnico em Desenvolvimento de Sistemas** (SENAI Santa Catarina).

- **Turma:** DS25/01 M03
- **Docente:** Ewerton de Oliveira Cercal
- **Estudante:** Guilherme Gon Wiemes
- **Tema:** *Persona 3 Reload* — Experiência cinematográfica controlada por rolagem e formulário de recrutamento para o esquadrão **S.E.E.S.** (*Specialized Extracurricular Execution Squad*).

---

## Sobre o Projeto

A aplicação apresenta uma experiência de página única dividida em três momentos:

1. **Introdução Cinematográfica (controlada pelo scroll):**
   - Revelação sílaba por sílaba (`PER - SO - NA`) com áudio sincronizado, seguida do logotipo de *Persona 3 Reload*.
   - Descida pela torre de **Tartarus**, transição pela porta da **Sala de Veludo** e subida no elevador (com vídeos controlados pela rolagem e trilha *Aria of the Soul*).
   - Encontro e diálogo interativo com **Igor** (avanço manual por `Espaço`, `Enter` ou clique).
2. **Livro do Contrato 3D (Formulário S.E.E.S.):**
   - Livro em perspectiva 3D que se abre conforme o usuário rola até a seção do formulário.
   - Campos de dados cadastrais, questionário temático, perfil de combate (com campo numérico de **Nível de aptidão**), declaração de vontade e **assinatura desenhada à mão** (`<canvas>`).
   - Ao confirmar um envio válido, a capa se fecha e o livro se dissolve em **fogo azul**, exibindo o cartão de confirmação com o resultado calculado.
3. **Elenco S.E.E.S. (Roster):**
   - Galeria interativa com os membros do esquadrão, mantendo responsividade para telas de computador e celular.

---

## Estrutura do Repositório

```text
site-avaliacao-pratica/
├── index.html          # Estrutura semântica, cena cinematográfica, formulário e roster
├── css/
│   └── style.css       # Estilos, animações via scroll, livro 3D, responsividade mobile
├── js/
│   └── script.js       # Timeline, diálogo do Igor, canvas de assinatura, validação e fogo azul
├── img/                # Imagens dos personagens, logotipo, Tartarus e fundo da Sala de Veludo
├── video/              # Vídeos da porta e do elevador da Sala de Veludo
├── audio/              # Sussurros ("PER", "SO", "NA") e trilha "Aria of the Soul"
└── README.md           # Documentação do projeto
```

---

## Validação, Tratamento de Erros e Cálculo do Formulário

O envio do formulário (`#sees-form`) é interceptado via JavaScript (`submit` com `preventDefault()`), sem recarregar a página:

1. **Validação de campos obrigatórios:**
   - Verifica todos os campos `required` (texto, seleção, data, e-mail, botões de opção, área de texto com mínimo de 20 caracteres e assinatura desenhada no `<canvas>`).
   - Campos inválidos recebem destaque visual (`.is-invalid`) e mensagens de orientação diretamente na página.
2. **Sanitização numérica e tratamento de exceções (`try / catch`):**
   - O campo numérico **Nível de aptidão** (`1` a `99`) é validado pela função `parseStrictInt`, que rejeita valores vazios, não inteiros ou fora do intervalo permitido, lançando a exceção customizada `ContractValidationError`.
   - O bloco `try / catch` exibe a mensagem de erro no banner `#form-status`, destaca o campo com problema e rola a tela até ele, mantendo a página totalmente funcional após qualquer envio recusado.
3. **Cálculo de resultado (`calculateCombatProfile`):**
   - A partir do nível de aptidão validado, o sistema calcula:
     - **Poder de Combate:** `Math.round(aptitude * 18)` pontos
     - **Rank:**
       - `S`: 1600 pts ou mais
       - `A`: 1100 a 1599 pts
       - `B`: 650 a 1099 pts
       - `C`: 300 a 649 pts
       - `D`: abaixo de 300 pts
   - Os dados aprovados são salvos localmente em `localStorage` (`sees-applications`) e exibidos no cartão de confirmação (`#sees-confirm`).

---

## Registro de Testes do Formulário

| Caso de Teste | Entrada / Ação | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| Envio com campos vazios | Clicar em enviar sem preencher campos obrigatórios | Envio bloqueado; banner de erro exibido e campos destacados | Aprovado |
| Aptidão fora do intervalo | Informar `0`, `100` ou número decimal em `Nível de aptidão` | `ContractValidationError` exibida informando intervalo inteiro de `1` a `99`; página continua responsiva | Aprovado |
| Declaração curta | Digitar menos de 20 caracteres em `Declaração de Vontade` | Campo destacado com orientação de mínimo de 20 caracteres | Aprovado |
| Sem assinatura | Preencher tudo, mas deixar o `<canvas>` de assinatura vazio | Envio recusado solicitando a assinatura na linha | Aprovado |
| Envio válido | Preencher todos os campos corretamente (ex.: aptidão `50`), assinar e enviar | Livro fecha, animação de fogo azul executa e exibe `900 pts (Rank B)` com ID `S.E.E.S - 10` | Aprovado |

---

## Como Executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente no navegador (duplo clique) ou utilize um servidor local (como a extensão **Live Server** no VS Code ou `python3 -m http.server`).
   - *Observação (Linux):* caso utilize um navegador instalado via Flatpak/Snap com sandbox restrito ao abrir por duplo clique, prefira um navegador nativo ou libere acesso à pasta do projeto para que o CSS, JS e mídias locais carreguem normalmente.

---

## Origem dos Recursos e Uso de Inteligência Artificial

Este projeto tem finalidade exclusivamente educacional, inspirado em *Persona 3 Reload* (ATLUS / SEGA).

- **Vídeos (`video/`):** capturados diretamente a partir de gravações próprias de gameplay do jogo (*Persona 3 Reload*).
- **Imagens (`img/`):** obtidas através da **Persona Wiki** (Megami Tensei Wiki): <https://megamitensei.fandom.com/>.
- **Áudios (`audio/`):** trechos de áudio e trilha temática de *Persona 3 Reload* utilizados apenas para fins educacionais.
- **Fontes:** carregadas via folhas de estilo externas (`BM space`, `FOT-NewRodin Pro`, `Cinzel` e `EB Garamond`).
- **Uso de Inteligência Artificial:** foi utilizada a ferramenta **Antigravity AI** como apoio para aprimorar a redação deste `README.md` e auxiliar na implementação de partes mais complexas do código, especificamente:
  - A sequência inicial com o sussurro/voz de `"PER - SO - NA"` sincronizada com a rolagem;
  - O sistema de diálogo interativo com o Igor (controle de avanço);
  - O contrato ter uma impressão 3d;
  - O campo de assinatura desenhado com o mouse/toque em `<canvas>`;
  - O efeito visual de queima/dissolução em fogo azul do livro do contrato após o envio;
  - Outras partes do código;