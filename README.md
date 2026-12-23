# Controle de pneus

Sistema web para gestão de pneus de frota: cadastro manual ou por planilha, inspeções de sulco e pressão, rodízio, recapagem, descarte, CPK, alertas e previsão de troca.

## Arquivos

- `index.html`, `style.css`: página e visual
- `model.js`: dados e cálculos
- `planilha.js`: importação e exportação de planilhas
- `app.js`: telas e gravação
- `xlsx.full.min.js`: SheetJS 0.20.3 (licença em `LICENSE-sheetjs.txt`)

## Gravação de dados

O banco de dados, os downloads e a análise por IA são fornecidos pelo claude.ai (`claude.use`). Aberto em outra hospedagem, o sistema funciona, mas **o que for cadastrado some ao fechar a página**. Para gravar fora do claude.ai é preciso ligar um banco de dados próprio em `app.js`.

Não coloque dados reais da frota neste repositório.
