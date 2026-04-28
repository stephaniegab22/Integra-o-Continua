# Válido
caminhos:
  - '**/README.md'

# Inválido - cria um erro de análise que
# impede a execução do seu fluxo de trabalho.
caminhos:
- '**/README.md'

# Válido
branches: [main, 'release/v[0-9].[0-9]']

# Inválido - gera um erro de análise 
branches: [main, 'release/v[0-9].[0-9]']
