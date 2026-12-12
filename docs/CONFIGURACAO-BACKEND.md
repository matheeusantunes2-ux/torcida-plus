# Configuração do backend TORCIDA+

Este documento descreve as variáveis lidas por `backend/config/settings.py`.

## Desenvolvimento local

- `DJANGO_DEBUG=true`
- `DJANGO_SECRET_KEY`: defina uma chave local própria; o fallback do código é apenas para desenvolvimento.
- `DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,testserver`
- Banco padrão: SQLite em `backend/db.sqlite3`.

## Produção (Render ou outro host)

Configure os valores no painel de variáveis do serviço, nunca no Git:

- `DJANGO_DEBUG=false`
- `DJANGO_SECRET_KEY`: segredo forte e exclusivo, gerado pelo provedor.
- `DJANGO_ALLOWED_HOSTS`: domínio do backend, sem protocolo (ex.: `api.exemplo.com`).
- `DB_ENGINE=django.db.backends.postgresql`
- `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT=5432`
- `CORS_ALLOWED_ORIGINS`: origens completas do frontend, separadas por vírgula.
- `CSRF_TRUSTED_ORIGINS`: origens HTTPS confiáveis, separadas por vírgula.

O driver PostgreSQL correspondente precisa estar listado nas dependências do backend antes de ativar PostgreSQL. Não altere o banco de produção sem confirmar backup e migrações.

## Observações importantes

1. Não publique chaves, senhas ou URLs de conexão com credenciais.
2. O backend deve executar migrações antes de receber tráfego.
3. Configure armazenamento persistente ou serviço de mídia para uploads; o diretório local não é garantia de persistência em deploy.
4. Antes de liberar produção, executar verificações Django, testes automatizados, validação de permissões e teste de recuperação de backup.
5. A configuração de CORS deve listar apenas os domínios realmente usados pelo frontend.
