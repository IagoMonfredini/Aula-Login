# Configurar o alembic

Inicie o alembic

no terminal: python -m alembic init migrations

#Edite o arquivo alembic.init na linha 89 e deixe assim:
sqlalchemy.url = 

#Depois edite o arquivo migrations/env.py

# Rodar o alembic - criar um migrations

python -m alembic revision --autogenerate -m "Criar tabela usuarios"

# Aplique a migration

python -m alembic upgrade head