# Automação Selenium IDE + GitHub Pages – URGEN (UC005)

Esta pasta contém o projeto pronto de automação funcional no **Selenium IDE** cobrindo todos os **7 Casos de Teste (`CT-01` a `CT-07`)** do Caso de Uso **UC005 – Calcular Novo Salário Anual e Consultar Histórico** (Grupo 16 – TQSW 2026).

---

## 1. Como publicar o protótipo no GitHub Pages (1 única vez)

1. Faça `git add .`, `git commit` e `git push` para o ramo `main` do repositório `guicarramiloCEUB/testes`.
2. No GitHub, abra o repositório e acesse **Settings → Pages**.
3. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
4. Em **Branch**, selecione **`main`** e pasta **`/ (root)`**, depois clique em **Save**.
5. Aguarde ~1 minuto. Seu protótipo ficará publicado em:
   * `https://guicarramiloceub.github.io/testes/` (redireciona automaticamente)
   * `https://guicarramiloceub.github.io/testes/prototipo-urgen/` (URL direta usada no Selenium IDE)

> **Dica:** O arquivo `.nojekyll` na raiz do repositório garante que o GitHub Pages publique os arquivos estáticos diretamente, sem erros de build com os `.docx`.

---

## 2. Como demonstrar a automação ao vivo (sem serviço local)

1. Instale a extensão gratuita **Selenium IDE** no navegador (Chrome, Edge ou Firefox).
2. Abra a extensão **Selenium IDE** e clique em **Open an existing project**.
3. Selecione o arquivo:
   ```
   testes-selenium/URGEN-UC005-SeleniumIDE.side
   ```
4. Verifique que a **Playback base URL** está preenchida com:
   ```
   https://guicarramiloceub.github.io/testes/prototipo-urgen/
   ```
5. Clique em **Run all tests** (ou execute um CT por vez). Se quiser que o professor acompanhe cada clique com calma na apresentação, reduza a velocidade no ícone de velocímetro do Selenium IDE.

---

## 3. Resultado esperado na execução (`CT-01` a `CT-07`)

Cada teste limpa o `localStorage` no início para ser 100% independente e repetível:

| Caso de Teste | O que valida automaticamente | Resultado na execução |
| :--- | :--- | :--- |
| **CT-01** | Cálculo anual Professor (`Prof. João Silva` = `R$ 11.475,00`), confirmação `RF017` e registro `FECHAMENTO_SALARIAL_ANUAL` no log | ✅ **Aprovado** |
| **CT-02** | Cálculo anual Funcionário (`Ana Paula Costa` = `R$ 6.396,00` – Função `+15%` + Avaliação 9,5 `+8%`) | ✅ **Aprovado** |
| **CT-03** | Isolamento de evoluções `Recusadas` e `Pendentes` para `Carlos Mendes` (esperado `R$ 6.720,00`, obtido `R$ 7.440,00`) | ❌ **Falha esperada (reproduz `DEF-01` do TCD ao vivo!)** |
| **CT-04** | Servidor sem evoluções (`Marcos Pereira` mantém `R$ 4.800,00` com aviso *Sem novas evoluções no ano*) | ✅ **Aprovado** |
| **CT-05** | Cancelamento na caixa de confirmação crítica (`RF017`), mantendo `2026` como `Em Aberto` | ✅ **Aprovado** |
| **CT-06** | Bloqueio ao tentar calcular `2027` sem tabela de regras parametrizadas (`E1`) | ✅ **Aprovado** |
| **CT-07** | Bloqueio contra fechamento duplicado de `2026` (`E2`) + login como `Prof. João Silva` validando histórico individual (`RF010` / RBAC) | ✅ **Aprovado** |

> **Nota sobre o `CT-03`:** Ele falha propositalmente em vermelho para demonstrar ao vivo exatamente o defeito **`DEF-01`** documentado na Seção 5 e 6 do TCD (taxa de 6/7 = 85,7% no 1º ciclo).
