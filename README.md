# FROST APOSTAS BOT

Bot em Python usando discord.py com apostas, Pix, painel ADM e sistema de tickets.

## Arquivos

- `.env` - token do bot
- `main.py` - codigo principal
- `requirements.txt` - dependencias
- `README.md` - instrucoes

## Como rodar

```bash
python -m pip install -r requirements.txt
python main.py
```

## Comandos principais

- `/config` - painel de configuracao do servidor
- `/admconfig` - ADM fica online/offline e gerencia o proprio Pix
- `/criarfila` - cria uma fila manual
- `/criartodasfilas` - cria varias filas por modo e valor
- `/cadastrarpix` - cadastra nome e chave Pix
- `/removerpix` - remove seu Pix
- `?config` - painel da aposta dentro do canal de pagamento

## Tickets

- `/configticket` - configura cargo staff e categoria dos tickets
- `/ticket` - cria o painel com titulo, mensagem e imagem PNG opcional
- `/veravaliacoes` - mostra quantas avaliacoes cada estrela recebeu

Opcoes do painel de ticket:

- Falar com o suporte
- Fazer uma denuncia
- Fazer parceria

Ao fechar o ticket, o canal apaga depois de 5 segundos e o usuario recebe uma avaliacao no privado.