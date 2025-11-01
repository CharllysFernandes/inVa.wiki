# ❓ Perguntas Frequentes (FAQ)

Respostas para as perguntas mais comuns sobre a extensão inVa.

## 📦 Instalação e Configuração

### A extensão está disponível na Chrome Web Store?
**Não ainda.** A extensão está em desenvolvimento ativo e será publicada nas lojas oficiais em breve. Por enquanto, use a [[Instalação|instalação manual]].

### Funciona no Firefox ou Safari?
**Não.** Atualmente a extensão é compatível apenas com:
- Google Chrome (versão 88+)
- Microsoft Edge (versão 88+)

Ambos usam Manifest V3 do Chromium.

### Preciso configurar algo após instalar?
Geralmente não. A extensão vem pré-configurada com padrões que funcionam para a maioria dos ambientes InvGate. Se necessário, você pode ajustar a URL monitorada no popup.

## 🔒 Segurança e Privacidade

### A extensão acessa meus dados pessoais?
**Não.** A extensão:
- Armazena dados apenas **localmente** no seu navegador
- Não envia dados para servidores externos
- Não coleta telemetria ou analytics
- Não rastreia sua navegação

### Quais permissões a extensão precisa?
- `storage`: Para salvar rascunhos localmente
- `activeTab`: Para interagir com a aba atual
- `<all_urls>`: Para detectar páginas do InvGate

Todas as permissões são necessárias para funcionalidade básica.

### É seguro usar em ambiente corporativo?
Sim, desde que:
- Verifique políticas internas sobre extensões
- A extensão não altera código-fonte do InvGate
- Todos os dados ficam no navegador local
- Código-fonte é aberto e auditável

## 💬 Funcionalidades

### O painel não aparece na página
Possíveis causas:
1. A URL atual não corresponde ao padrão configurado
2. A página ainda está carregando
3. A extensão está desabilitada

**Solução**: Verifique a configuração de URL no popup e recarregue a página.

### Meu texto desapareceu!
**Comportamento esperado.** A extensão limpa automaticamente o rascunho após detectar envio do formulário. Isso é intencional para manter o campo pronto para o próximo chamado.

### Posso salvar múltiplos rascunhos?
**Sim**, mas são isolados por URL. Cada página mantém seu próprio rascunho. Não há compartilhamento entre abas ou páginas diferentes.

### A sincronização não está funcionando
Certifique-se que:
1. O CKEditor já carregou completamente
2. Você clicou no botão "Aplicar"
3. Não há erros no console (F12)

Se persiste, ative [[Como Usar#Cenário 3: Debugging de Problemas|modo debug]] e reporte.

### Posso usar em qualquer editor de texto?
A extensão foi projetada especificamente para **CKEditor** usado pela InvGate. Pode não funcionar corretamente com outros editores.

## 🔄 Atualizações e Manutenção

### Como sei se há uma atualização disponível?
- **Via loja**: Atualizações são automáticas (quando publicada)
- **Manual**: Verifique [Releases](https://github.com/CharllysFernandes/inVa/releases) periodicamente

### Vou perder meus dados ao atualizar?
**Não.** Dados no `chrome.storage` são preservados entre atualizações. Mas é boa prática fazer backup de rascunhos importantes antes.

### A extensão consome muitos recursos?
**Não.** A extensão é leve:
- Tamanho: < 200KB
- Memória: < 10MB em uso normal
- CPU: Mínima (event-driven)

## 🐛 Problemas e Suporte

### Encontrei um bug, como reporto?
1. Ative modo debug no popup
2. Reproduza o problema
3. Capture logs (botão "Visualizar Logs")
4. Abra uma [Issue](https://github.com/CharllysFernandes/inVa/issues/new?labels=bug)
5. Inclua: versão, navegador, logs, steps para reproduzir

### Tenho uma sugestão de funcionalidade
Ótimo! Abra uma [Issue](https://github.com/CharllysFernandes/inVa/issues/new?labels=enhancement) ou [Discussion](https://github.com/CharllysFernandes/inVa/discussions) descrevendo a ideia.

### A extensão parou de funcionar após atualização do InvGate
O InvGate pode ter mudado a estrutura da página. Por favor reporte imediatamente para que possamos corrigir.

## 💻 Para Desenvolvedores

### Posso contribuir com código?
**Sim!** O projeto é open-source. Consulte [[Contribuindo|Como Contribuir]].

### Como faço o setup de desenvolvimento?
Veja o guia [[Desenvolvimento|Começando]].

### Onde está a documentação técnica?
- [[Arquitetura|Arquitetura]] - Design do sistema
- [[API Reference|API Reference]] - Referência da API
- [Código-fonte](https://github.com/CharllysFernandes/inVa)

### Posso fazer um fork?
Sim, o projeto usa licença MIT. Veja o arquivo [LICENSE](https://github.com/CharllysFernandes/inVa/blob/main/LICENSE).

## 📊 Dados e Storage

### Onde ficam salvos meus rascunhos?
No `chrome.storage.local` do seu navegador. Especificamente:
- Chave: `inva:comment:<url-hash>`
- Dados: Texto do rascunho + timestamp

### Como limpar todos os dados?
No popup, clique em "Limpar Storage". Isso remove:
- Todos os rascunhos
- Logs de debug
- Configurações personalizadas

**Atenção**: Esta ação é irreversível!

### Os dados são sincronizados entre dispositivos?
**Não.** A extensão usa `chrome.storage.local`, que é local ao navegador. Para sincronização, seria necessário usar `chrome.storage.sync` (não implementado).

## 🌐 Compatibilidade

### Funciona com todas as versões do InvGate?
A extensão foi testada com versões recentes. Se sua organização usa uma versão muito antiga ou customizada, pode haver incompatibilidades.

### Funciona em outras plataformas de Service Desk?
**Não.** A extensão foi desenvolvida especificamente para InvGate Service Desk e depende de seletores CSS e comportamentos específicos desta plataforma.

### Preciso de permissões de administrador?
**Para usar**: Não, desde que seu navegador permita instalar extensões.  
**Para instalar via loja**: Não, quando publicada.  
**Para desenvolvimento**: Não, mas precisa do Node.js instalado.

## 📱 Outros

### Existe versão mobile?
Não. Extensões de navegador não são suportadas em navegadores mobile.

### Posso usar em vários navegadores ao mesmo tempo?
Sim, mas precisará instalar em cada navegador separadamente. Dados não são compartilhados entre navegadores.

### A extensão tem telemetria ou analytics?
**Não.** Zero coleta de dados. O código é auditável no [GitHub](https://github.com/CharllysFernandes/inVa).

---

## ❓ Não encontrou sua resposta?

- 📖 Consulte a documentação completa: [[Home|Início]]
- 🐛 Problemas técnicos: [[Troubleshooting|Troubleshooting]]
- 💬 Discussões: [GitHub Discussions](https://github.com/CharllysFernandes/inVa/discussions)
- 🐛 Reportar bug: [GitHub Issues](https://github.com/CharllysFernandes/inVa/issues)

---

**Esta FAQ está desatualizada?** Contribua com melhorias no [repositório da Wiki](https://github.com/CharllysFernandes/inVa.wiki.git)!
