# Desafio Final de Testes de API — QE Bookstore

Collection Bruno com a resolução do Desafio Final da cadeira de Integração da **Accenture QE Academy**, executada contra a **QE Bookstore API** (`https://qe-bookstore-api-academy.abacusai.app`).

**Autor:** Luis Augusto
**Ferramenta:** Bruno v4.4.0 (formato OpenCollection YAML)
**Última execução completa no Runner:** 17/12/2026, com **57 de 57 requisições aprovadas e 0 falhas**
**Quality Gate:** ✅ **APROVADO COM RESSALVAS**
**Relatório de execução:** https://claude.ai/artifact/9Nbd3GzEN2Vdoo2dXQ8uh4

---

## Estrutura

| Pasta | Desafio | O que valida |
|---|---|---|
| `001- Catalogo` | 001 | Catálogo público acessível sem token (8 livros) |
| `002-Cadastro` | 002 | Cadastro de usuário válido (201) e gravação do `userId_01` |
| `003-Token` | 003 | Geração do JWT (200) e senha errada (`Failed`, "Usuário ou senha inválidos.") |
| `004-Fluxo` | 004 | Fluxo completo: criar usuário 02 → token → consultar perfil |
| `005-SemToken` | 005 | Endpoints protegidos sem token → 401 / code 1200 |
| `006-Colecao` | 006 | Adicionar livro à coleção e confirmar persistência |
| `007-SenhaFraca` | 007 | 4 senhas fracas rejeitadas → 400 / code 1300 (mensagem genérica) |
| `008-IDOR` | 008 | BOLA/IDOR (OWASP API1:2023): A tenta ler/deletar B → 403 / code 1403; B intacto |
| `009-ISBN` | 009 | ISBN inexistente e com formato inválido → 400 / code 1400, coleção sem efeito colateral |
| `010-TokensInvalidos` | 010 | Token aleatório, JWT `alg:none`, Bearer vazio, esquema errado → 401 / code 1200 |
| `Bonus-CicloDeVida` | Bônus | Ciclo de vida completo (POST/PUT/DELETE) e tentativa de B alterar livros de A → 403 |
| `Limpeza-Final` | Teardown | Exclui os usuários 01 e 02, confirma 404 e limpa as variáveis do ambiente |

Os ambientes ficam em `environments/`:
- **QA - Isolado**: o ambiente usado nos testes.
- **Produção — leitura**: só para consultas.

A URL de QA é a mesma da produção, conforme confirmado pelo instrutor.

---

## Como executar

1. Instale o [Bruno](https://www.usebruno.com/) (v4.x).
2. Clone o repositório:
   ```bash
   git clone https://github.com/LuisWebCoding/desafio-final-api-qe-academy.git
   ```
3. No Bruno, use **Open Collection** e selecione a pasta clonada.
4. Selecione o ambiente **QA - Isolado** no canto superior direito.
5. Na aba **Secrets** do ambiente, preencha a variável `password` com uma senha forte. Ela precisa ter maiúscula, minúscula, número e caractere especial, com no mínimo 8 caracteres.
   - Os tokens (`token`, `token_A`, `token_B`) são gerados automaticamente pelos scripts.
   - **Os segredos nunca são versionados.**
6. Clique com o botão direito na collection, escolha **Run**, depois **Run Collection**.
   - A ordem (seq) das pastas garante que os dados de teste sejam criados, usados e removidos na mesma execução.

### Via CLI (opcional)

```bash
npm install -g @usebruno/cli
bru run --env "QA - Isolado" --env-var password=<sua_senha_forte> --reporter-html relatorio.html
```

---

## Resultados

| Cenário | Esperado | Obtido |
|---|---|---|
| Sem token | 401 | 401 · code 1200 · "Usuário não autorizado!" |
| Senha fraca (×4) | 400 | 400 · code 1300 · mensagem genérica |
| IDOR (GET/DELETE de outro usuário) | 403 | 403 · code 1403 |
| ISBN inexistente / inválido | 400 | 400 · code 1400 · coleção inalterada |
| Tokens inválidos (×4) | 401 | 401 · code 1200 · sem vazamento de dados |
| Usuário excluído | 404 | 404 · code 1404 · "Usuário não encontrado." |

**Ressalvas do Quality Gate:**
- O header `x-envoy-*` é exposto nas respostas, o que vaza detalhes da infraestrutura.
- Um ISBN inexistente recebe 400 em vez de 404 / 422, o que é uma questão de semântica REST.
- Detalhes no relatório.

---

## Evidências

As capturas da execução estão em [`docs/evidencias/`](docs/evidencias/):
- Runner completo, de 001 até a Limpeza;
- variáveis do ambiente;
- Secrets mascarados;
- autenticação e testes do ataque IDOR (008-06).

---

## Segurança dos dados de teste

- Nenhuma senha real ou token é versionado. Os valores secretos ficam apenas na aba Secrets do Bruno local.
- As senhas que aparecem em `003b` e `007-*` são **entradas de teste propositalmente inválidas**.
- A pasta `Limpeza-Final` remove os usuários criados e zera as variáveis do ambiente ao final do Runner.
