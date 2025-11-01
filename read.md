alembic setup

terminal:

alembic init -t async alembic


alembic.ini


sqlalchemy.url=



alembic->env.py



from decouple import config as env_config
from app.db.base import Base  

# db er modde models.py create korbo oi khane models iimport korbo so bar bar ekhane asa lagbe na

from app.db import models 

# this is the Alembic Config object, which provides
# access to the values within the .ini file in use.
config = context.config

# Interpret the config file for Python logging.
# This line sets up loggers basically.
if config.config_file_name is not None:
    fileConfig(config.config_file_name)


DB_USER = env_config("DB_USER")
DB_PASSWORD = env_config("DB_PASSWORD")
DB_HOST = env_config("DB_HOST")
DB_PORT = env_config("DB_PORT", cast=int)
DB_NAME = env_config("DB_NAME")


DATABASE_URL = f"mysql+aiomysql://{DB_USER}:{DB_PASSWORD}@{DB_HOST}:{DB_PORT}/{DB_NAME}"

config.set_main_option("sqlalchemy.url", DATABASE_URL)


  url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,-------------------------------ata dite hobe
    )


def do_run_migrations(connection: Connection) -> None:
    context.configure(connection=connection,    target_metadata=target_metadata, compare_type=True) ------------ekaneo compare_type = Trued dewa lagbe

    with context.begin_transaction():
        context.run_migrations()



command:

alembic revision --autogenerate -m "create table"
alembic upgrade head