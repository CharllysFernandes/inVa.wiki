# 📖 Como Usar

Guia completo de uso da extensão inVa.

## 🎯 Visão Geral

A extensão inVa funciona em duas partes principais:
1. **Painel Assistente** injetado nas páginas do InvGate
2. **Popup** acessível através do ícone na barra de ferramentas

## 💬 Usando o Painel de Comentários

### Acessando o Painel

O painel aparece automaticamente quando você:
1. Acessa uma página de criação de chamado no InvGate
2. A URL corresponde ao padrão configurado (ex: `*/Request/Create`)

### Salvando Rascunhos

1. Digite seu comentário no campo de texto do painel inVa
2. O texto é salvo automaticamente no armazenamento local
3. O ícone de "status" indica que há conteúdo salvo

### Sincronização Automática

A extensão sincroniza automaticamente com o CKEditor:
- **Sincroniza para o editor** quando você clica em "Aplicar"
- **Detecta inline editors** (`contentEditable`)
- **Detecta iframe editors** (CKEditor classic)
- **Preserva formatação** básica (quebras de linha, espaços)

### Limpeza Automática

Após enviar o formulário:
- O rascunho é **automaticamente removido** do storage
- O campo fica **pronto para o próximo atendimento**
- Nenhuma ação manual é necessária

## 🛠️ Usando o Popup

### Abrindo o Popup

Clique no ícone da extensão inVa na barra de ferramentas.

### Funcionalidades do Popup

#### 1. Informações da Extensão
- **Logo** e nome da extensão
- **Versão atual** instalada

#### 2. Configuração de URL
- **Visualizar** a URL atual sendo monitorada
- **Editar** a URL para corresponder ao seu ambiente InvGate
- **Salvar** as alterações

#### 3. Ferramentas de Diagnóstico

**Modo Debug**
- Toggle ON/OFF para logging detalhado
- Quando ativo, gera logs no console do navegador
- Útil para troubleshooting

**Visualizar Logs**
- Abre uma janela com todos os logs capturados
- Formato: timestamp + mensagem + dados

**Limpar Logs**
- Remove todos os logs salvos
- Libera espaço no storage

**Limpar Storage**
- Remove TODOS os dados da extensão
- Incluindo: rascunhos, logs, configurações
- **Use com cuidado!**

## �� Fluxo de Trabalho Típico

### Cenário 1: Criar Novo Chamado

1. Acesse a página de criação de chamado no InvGate
2. O painel inVa aparece automaticamente
3. Digite suas anotações no painel
4. Clique em "Aplicar" para sincronizar com o CKEditor
5. Preencha os demais campos do formulário
6. Envie o formulário
7. O rascunho é limpo automaticamente

### Cenário 2: Trabalhar com Múltiplos Rascunhos

1. Para cada chamado, use o painel normalmente
2. O storage é isolado por URL
3. Cada página mantém seu próprio rascunho
4. Sincronização é independente entre abas

### Cenário 3: Debugging de Problemas

1. Ative "Modo Debug" no popup
2. Reproduza o problema
3. Clique em "Visualizar Logs"
4. Copie os logs relevantes
5. Reporte em uma [Issue](https://github.com/CharllysFernandes/inVa/issues/new)

## ⚙️ Configuração Avançada

### Personalizar URL Monitorada

Por padrão, a extensão monitora: `*/Request/Create`

Para alterar:
1. Abra o popup
2. Edite o campo "URL Pattern"
3. Use padrões como:
   - `*/Request/Create` - qualquer URL contendo isso
   - `https://seudominio.com/*` - qualquer página do domínio
   - `*/incident/*` - páginas de incidente
4. Clique em "Salvar"
5. Recarregue a página do InvGate

### Rate Limiting

A extensão implementa rate limiting automático:
- Máximo de **10 operações por segundo** no storage
- Evita sobrecarga e perda de dados
- Transparente para o usuário

## �� Interface do Painel

O painel injetado possui:

- **Título**: "Comentário Temporário"
- **Textarea**: Campo para escrever rascunhos
- **Contador de caracteres**: Mostra quantidade de texto
- **Botão "Aplicar"**: Sincroniza com CKEditor
- **Botão "Limpar"**: Remove o rascunho manualmente
- **Ícone de Status**: Indica estado (salvo/vazio/erro)

Estilos:
- **Prefixo CSS**: Todos os estilos usam `.inva-*` para evitar conflitos
- **Responsivo**: Adapta-se a diferentes tamanhos de tela
- **Tema**: Cores neutras que combinam com InvGate

## 💡 Dicas e Truques

### Atalhos de Teclado
- `Ctrl+Enter` (Windows) ou `Cmd+Enter` (Mac) no textarea aplica o texto

### Uso Eficiente
- Mantenha o modo debug **desativado** em uso normal (melhor performance)
- Limpe logs periodicamente se usa debug frequentemente
- Configure a URL uma única vez e esqueça

### Melhor Prática
- Use o painel para **templates** ou **frases comuns**
- Copie/Cole de outras fontes para facilitar documentação
- Revise no CKEditor antes de enviar (formatação final)

## 🐛 Problemas Comuns

### Painel não aparece
- Verifique se a URL atual corresponde ao padrão configurado
- Ative modo debug e verifique logs
- Recarregue a página

### Sincronização não funciona
- Aguarde o editor CKEditor carregar completamente
- Clique em "Aplicar" novamente
- Verifique se há erros no console (F12)

### Texto desaparece após reload
- Isso é esperado! O storage é limpo após envio
- Se precisar persistir, copie antes de enviar

## 📚 Recursos Adicionais

- [[Configuração|Configuração]] - Detalhes de configuração
- [[Troubleshooting|Troubleshooting]] - Solução de problemas
- [[FAQ|FAQ]] - Perguntas frequentes

---

**Dúvidas?** Consulte a [[FAQ|FAQ]] ou abra uma [Discussion](https://github.com/CharllysFernandes/inVa/discussions).
