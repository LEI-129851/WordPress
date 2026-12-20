# WordPress — Curriculum Vitae (Ficha 6)

Projeto individual realizado no âmbito da unidade curricular de **Engenharia de Software** (Iscte-IUL, 2026/2027) — **Ficha laboratorial nº 6 (Distribuição e operação de software)**, Tarefa C.

- **Autor:** Duarte Oliveira (LEI-129851)
- **GitHub:** [LEI-129851](https://github.com/LEI-129851)

---

## Portas e URLs de Acesso

| Serviço | URL | Porta |
| :--- | :--- | :---: |
| **WordPress (Site / CV)** | http://localhost | `80` |
| **WordPress (Administração)** | http://localhost/wp-admin/ | `80` |
| **phpMyAdmin** | http://localhost:8081 | `8081` |

---

## Credenciais de Acesso

### WordPress (`wp-admin`)
- **Utilizador:** `admin`
- **Password:** `duarteguiao6`

### MySQL / phpMyAdmin
- **Utilizador (admin):** `root`
- **Password (`root`):** `rootpass`
- **Utilizador da aplicação:** `wpuser`
- **Password da aplicação:** `wppass`
- **Base de dados:** `wordpress`

> *Nota:* Estas credenciais são exclusivas para ambiente local de avaliação académica (não usar em produção).

---

## Estrutura do Repositório

```text
WordPress/
├── docker-compose.yml   # Orquestração dos 3 contentores (MySQL, phpMyAdmin, WordPress)
├── .env                 # Variáveis de ambiente com as passwords da base de dados
├── db/
│   └── backup.sql       # Dump completo da base de dados MySQL (mysqldump)
├── wp-content/          # Temas, plugins e uploads do WordPress
└── README.md            # Documentação, portas e credenciais de acesso
```

---

## Como Executar Localmente

1. Garantir que o **Docker Desktop** está em execução.
2. Na raiz deste repositório, executar:
   ```bash
   docker compose up -d
   ```
3. Aguardar até que os contentores fiquem ativos (`docker compose ps`).
   - Na primeira execução, o MySQL importa automaticamente o ficheiro `db/backup.sql`.
4. Aceder ao site em **http://localhost**, ao painel de administração em **http://localhost/wp-admin/** e ao phpMyAdmin em **http://localhost:8081**.
5. Para parar os contentores:
   ```bash
   docker compose down
   ```
