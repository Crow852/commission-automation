# Commission Automation

Automated system that fetches commission reports from Google Drive and sends them via email to each franchisee — replacing a two-day manual process with a single command.

## The Problem

Every month, the operations team had to manually download commission reports from Google Drive and email each franchisee their individual statement along with fiscal invoice instructions. With dozens of franchisees, this took **two full working days**.

## The Solution

A Python automation that:

1. Reads commission data and franchisee contacts from a JSON config
2. Fetches the correct report files from Google Drive for each franchisee
3. Sends personalized emails with the correct attachments via Gmail API
4. Processes sends in batches to respect Gmail rate limits
5. Logs every send — successes and failures — for audit purposes

## Results

- **2 working days → ~15 minutes** per monthly cycle
- Zero emails sent to the wrong franchisee
- Full send log for audit trail

## Tech Stack

- **Python 3.13**
- **Google Drive API** — file fetching
- **Gmail API** — email sending with attachments
- **OAuth2** — secure authentication with token refresh
- **Batch processing** — 10 emails per batch with configurable intervals

## Project Structure

```
├── main.py                        # Drive folder scanner
├── envio_emails.py                # Core email sending logic
├── listar_arquivos_por_mes.py     # Maps reports to franchisees
├── atualizar_pastas_licenciados.py # Syncs franchisee folder structure
├── leitor_planilha.py             # Reads franchisee data
├── interface_envio.py             # GUI for manual runs
├── executar_tudo.py               # Orchestrator
└── requirements.txt
```

## Setup

```bash
pip install -r requirements.txt
```

Configure your credentials:

```bash
# Place your Google service account key at:
automacao-comissoes.json

# Place your OAuth2 credentials at:
credentials_oauth.json
```

Run authentication once:

```bash
python autenticar_oauth.py
```

Run the full automation:

```bash
python executar_tudo.py
```

## Configuration

Franchisee data is loaded from `dados_licenciados.json`:

```json
{
  "Franchisee Name": {
    "email": "contact@example.com",
    "comissao": "R$ 1.500,00",
    "mensagem": "Optional individual note"
  }
}
```

## Requirements

- Google Cloud project with Drive API and Gmail API enabled
- OAuth2 credentials with `gmail.send` and `drive.readonly` scopes
- Python 3.10+
