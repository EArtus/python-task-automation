# Automação de tarefas com Python

Demonstração de automação de cadastro de produtos a partir de uma planilha CSV, usando PyAutoGUI e pandas. O script opera mouse e teclado por coordenadas de tela; não é uma integração via API.

## Arquivos
- `codigo.py`: fluxo de cadastramento.
- `pegar_posicao.py`: auxílio para identificar coordenadas.
- `produtos.csv`: base de exemplo.
- `requirements.txt`: dependências.

## Preparação
```bash
git clone https://github.com/EArtus/python-task-automation.git
cd python-task-automation
python -m pip install -r requirements.txt
```
Antes de executar, revise a URL, as coordenadas, o layout da tela e a base de teste. Utilize somente um ambiente autorizado de demonstração; não automatize o cadastro em produção sem testes e autorização. Para parar a execução, mova o mouse para um canto da tela (fail-safe padrão do PyAutoGUI).

## Validação sugerida
Teste inicialmente uma única linha do CSV, confirme os campos preenchidos e valide o resultado antes de ampliar o lote.


## Status
Projeto de estudo/portfólio, sem garantia de uso em produção. A execução ponta a ponta precisa ser validada no ambiente indicado. Use dados fictícios nos testes.
