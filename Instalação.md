# 📥 Instalação

Guia completo para instalar a extensão inVa no seu navegador.

## 🎯 Pré-requisitos

- Google Chrome versão 88+ **OU** Microsoft Edge versão 88+
- Permissão para instalar extensões (verifique políticas da sua organização)

## 🚀 Método 1: Instalação via Loja (Recomendado)

> ⚠️ **Em breve**: A extensão ainda não está publicada nas lojas oficiais.

Quando publicada, você poderá instalar diretamente de:
- [Chrome Web Store](#) (em breve)
- [Edge Add-ons](#) (em breve)

## 🛠️ Método 2: Instalação Manual (Desenvolvedor)

### Passo 1: Baixar a Extensão

#### Opção A: Download do Release

1. Acesse a página de [Releases](https://github.com/CharllysFernandes/inVa/releases)
2. Baixe o arquivo `inVa-vX.X.X.zip` da versão mais recente
3. Descompacte o arquivo em uma pasta de sua escolha

#### Opção B: Clonar o Repositório

```bash
# Clone o repositório
git clone https://github.com/CharllysFernandes/inVa.git

# Entre na pasta
cd inVa

# Instale as dependências
npm install

# Faça o build
npm run build
```

### Passo 2: Carregar a Extensão

#### No Google Chrome

1. Abra o Chrome e acesse: `chrome://extensions`
2. Ative o **Modo do desenvolvedor** (switch no canto superior direito)
3. Clique em **Carregar sem compactação**
4. Selecione a pasta `dist/` (se fez build) ou a pasta descompactada do ZIP
5. A extensão aparecerá na lista e estará ativa

#### No Microsoft Edge

1. Abra o Edge e acesse: `edge://extensions`
2. Ative o **Modo do desenvolvedor** (switch na barra lateral esquerda)
3. Clique em **Carregar sem compactação**
4. Selecione a pasta `dist/` (se fez build) ou a pasta descompactada do ZIP
5. A extensão aparecerá na lista e estará ativa

### Passo 3: Fixar a Extensão (Opcional)

Para acesso rápido:

1. Clique no ícone de **Extensões** (🧩) na barra de ferramentas
2. Localize **inVa**
3. Clique no ícone de **pin** (📌) para fixar na barra

## ✅ Verificar Instalação

Para confirmar que a extensão está funcionando:

1. Clique no ícone da extensão **inVa** na barra de ferramentas
2. O popup deve abrir mostrando:
   - Logo da extensão
   - Versão atual
   - Painel de configuração
   - Ferramentas de diagnóstico

3. Acesse uma página do InvGate Service Desk
4. O painel assistente deve aparecer automaticamente na página de criação de chamados

## 🔄 Atualizar a Extensão

### Via Loja Oficial
As atualizações serão automáticas quando a extensão estiver publicada.

### Instalação Manual

1. Baixe a nova versão do [Release](https://github.com/CharllysFernandes/inVa/releases)
2. Descompacte em uma **nova pasta** (ou sobrescreva a anterior)
3. Vá em `chrome://extensions` ou `edge://extensions`
4. Clique em **Recarregar** (ícone de refresh) na extensão inVa
5. Confirme que a versão foi atualizada no popup

**Ou via Build:**

```bash
cd inVa
git pull origin main
npm install
npm run build
```

Depois recarregue a extensão no navegador.

## 🗑️ Desinstalar

### Google Chrome
1. Acesse `chrome://extensions`
2. Localize **inVa**
3. Clique em **Remover**
4. Confirme a remoção

### Microsoft Edge
1. Acesse `edge://extensions`
2. Localize **inVa**
3. Clique em **Remover**
4. Confirme a remoção

> 💡 **Nota**: Remover a extensão NÃO apaga os dados salvos no `chrome.storage`. Para limpar completamente, use a opção "Limpar Storage" no popup antes de desinstalar.

## 🐛 Problemas na Instalação?

Consulte a página de [[Troubleshooting|Troubleshooting]] ou abra uma [issue](https://github.com/CharllysFernandes/inVa/issues/new?labels=bug).

### Erros Comuns

#### "O pacote é inválido"
- Certifique-se de ter descompactado o arquivo ZIP
- Verifique se a pasta contém o arquivo `manifest.json`

#### "Falha ao carregar extensão"
- Verifique se selecionou a pasta correta (deve conter `manifest.json`)
- Tente fazer o build novamente: `npm run clean && npm run build`

#### Extensão não aparece após instalação
- Recarregue a página de extensões (F5)
- Verifique se o modo desenvolvedor está ativado
- Reinicie o navegador

## 📚 Próximos Passos

Agora que você instalou a extensão:

1. [[Como Usar|Como-Usar]] - Aprenda a usar a extensão
2. [[Configuração|Configuração]] - Configure a URL da InvGate
3. [[FAQ|FAQ]] - Perguntas frequentes

---

**Precisa de ajuda?** Entre em contato através das [Issues](https://github.com/CharllysFernandes/inVa/issues) ou [Discussions](https://github.com/CharllysFernandes/inVa/discussions).
