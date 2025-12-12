# 📧 n8n-prospec-mail

Automação de envio de emails de prospecção utilizando Gmail + n8n

## 📋 Sobre o Projeto

Este repositório contém workflows do n8n para automatizar o envio de emails de prospecção através do Gmail. A solução oferece duas funcionalidades principais:

- **Envio de Emails**: Workflow automatizado para enviar emails de prospecção em massa
- **Descadastramento**: Workflow para gerenciar solicitações de opt-out

## 🚀 Funcionalidades

- ✅ Envio automatizado de emails via Gmail
- ✅ Gestão de descadastramento de contatos
- ✅ Personalização de mensagens
- ✅ Integração nativa com n8n
- ✅ Fácil configuração e implantação

## 📦 Arquivos do Repositório

- `Email Prospec_Envio.json` - Workflow para envio de emails de prospecção
- `Email Prospect_ Descadastrar.json` - Workflow para gerenciar descadastramentos

## 🔧 Pré-requisitos

Antes de começar, certifique-se de ter:

- [n8n](https://n8n.io/) instalado (versão self-hosted ou cloud)
- Conta Gmail configurada
- Credenciais do Gmail configuradas no n8n

## 📥 Como Usar

### 1. Importar os Workflows

1. Acesse sua instância do n8n
2. Clique em "Import from File" ou "Importar de Arquivo"
3. Selecione o arquivo `.json` desejado
4. Configure as credenciais do Gmail quando solicitado

### 2. Configurar o Gmail

1. No n8n, vá em **Credentials** (Credenciais)
2. Adicione uma nova credencial do tipo **Gmail OAuth2**
3. Siga as instruções para autorizar o acesso

### 3. Personalizar o Workflow

1. Abra o workflow importado
2. Ajuste os parâmetros conforme sua necessidade:
   - Lista de contatos
   - Conteúdo do email
   - Assunto
   - Configurações de envio

### 4. Ativar o Workflow

1. Teste o workflow com alguns contatos
2. Após validar, ative o workflow para execução automática

## ⚙️ Configurações Recomendadas

- Configure intervalos adequados entre envios para evitar limites do Gmail
- Utilize variáveis para personalizar os emails
- Mantenha uma lista atualizada de opt-outs
- Monitore os logs de execução regularmente

## 🔒 Limites do Gmail

Esteja ciente dos limites de envio do Gmail:

- Gmail gratuito: ~500 emails/dia
- Google Workspace: ~2000 emails/dia

Respeite sempre as boas práticas de email marketing e a LGPD.

## 🐛 Problemas e Suporte

Encontrou algum problema ou tem alguma dúvida? 

**Abra uma [Issue](https://github.com/netonevess/n8n-prospec-mail/issues/new)** descrevendo:

- O que você estava tentando fazer
- O comportamento esperado
- O que aconteceu na prática
- Prints ou logs de erro (se houver)

Ficarei feliz em ajudar a resolver!

## 🤝 Como Contribuir

Contribuições são sempre bem-vindas! Para contribuir:

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🔗 Links Úteis

- [Documentação do n8n](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [Gmail API Limits](https://developers.google.com/gmail/api/reference/quota)

## 👤 Autor

**Neto Neves**

- GitHub: [@netonevess](https://github.com/netonevess)

---

⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório!
