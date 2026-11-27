# Textos para o Painel da Chrome Web Store

Substitua `https://SEU-SITE.netlify.app` pela URL real após o deploy na Netlify.

---

## Product details (Detalhes do produto)

### Nome do item (Product name)
```
CBMMG - Reset de Senha (Sistemas PRODEMGE)
```

### Resumo (Summary) — até ~132 caracteres
```
Injeta a aba Reset Senha no SIGPBI para solicitar recuperação de senha dos sistemas PRODEMGE (SIAD, SIAF, SIGP, LOSG).
```

### Descrição (Description)
```
Extensão institucional da SDTS — Subdiretoria de Tecnologia e Sistemas do Corpo de Bombeiros Militar de Minas Gerais (CBMMG).

O que faz
• Injeta a aba “Reset Senha” nas páginas do SIGPBI que contenham o link AADP.
• Preenche automaticamente o número funcional e o e-mail institucional a partir da ficha/sessão.
• Envia a solicitação de reset à API oficial do CBMMG.
• Exibe o retorno na própria tela, com orientações ao usuário.

Sistemas suportados
• SIAD, SIAF, SIGP e LOSG (ambiente PRODEMGE).

Como usar
1. Acesse a ficha do militar no SIGPBI (página com o link AADP).
2. Abra a aba “Reset Senha”.
3. Confira os dados preenchidos automaticamente.
4. Clique em “Solicitar reset de senha”.

Observações
• Destinada a usuários já cadastrados. Novos acessos devem ser solicitados pela SDAL 2.
• Se o e-mail de confirmação não chegar em cerca de 1 minuto, tente a senha padrão — o reset pode já ter sido concluído.
• A extensão não solicita nem transmite a senha do usuário.

Desenvolvido por: SDTS / CBMMG
```

### Categoria
```
Productivity
```
(ou “Ferramentas” / Productivity — a mais próxima no painel)

### Idioma
```
Português (Brasil)
```

---

## URLs oficiais

### Homepage URL (Official URL)
```
https://SEU-SITE.netlify.app/
```

### Privacy Policy URL (obrigatória)
```
https://SEU-SITE.netlify.app/privacidade.html
```

### Support URL (opcional — se tiver portal interno, use-o)
```
https://SEU-SITE.netlify.app/
```

---

## Single purpose (Finalidade única)

### Single purpose description
```
Permitir que usuários autorizados do CBMMG solicitem o reset de senha dos sistemas PRODEMGE (SIAD, SIAF, SIGP e LOSG) a partir da ficha no SIGPBI, enviando número funcional e e-mail institucional à API oficial.
```

---

## Permission justifications (Justificativas de permissão)

### storage
```
Utilizada para armazenar preferências ou estado operacional mínimo da extensão no navegador. Não é usada para guardar senhas nem histórico sensível de solicitações.
```

### Host permission — https://resetapi.bombeiros.mg.gov.br/*
```
Necessária para enviar a solicitação de reset de senha (número funcional e e-mail institucional) exclusivamente à API oficial do CBMMG, sem depender de CORS da página do SIGPBI.
```

### Content script / host — https://sigpbicbmmg.mg.gov.br/* (e www)
```
Necessária para injetar a aba “Reset Senha” no SIGPBI, extrair o número funcional da ficha/sessão e exibir o formulário institucional no contexto correto (páginas com o link AADP). A extensão não atua em outros sites.
```

---

## Privacy practices / Data safety (Práticas de privacidade)

Respostas sugeridas (ajuste se o questionário mudar):

| Pergunta típica | Resposta sugerida |
|-----------------|-------------------|
| A extensão coleta dados do usuário? | **Sim** — número funcional e e-mail institucional |
| Finalidade | Autenticação / funcionalidade do produto (reset de senha) |
| Os dados são vendidos? | **Não** |
| Usados para publicidade? | **Não** |
| Transferidos a terceiros? | **Não** (apenas API institucional do CBMMG) |
| Criptografados em trânsito? | **Sim** (HTTPS) |
| Usuário pode solicitar exclusão? | Tratar via canais oficiais SDTS / TI (órgão público) |
| Coleta de dados de menores? | **Não** — uso institucional / adultos autorizados |

### Certificação / declaração curta (se pedirem texto livre)
```
Coletamos apenas número funcional e e-mail institucional para processar o reset de senha via API oficial do CBMMG (https://resetapi.bombeiros.mg.gov.br). Não vendemos dados, não usamos para anúncios e não compartilhamos com terceiros comerciais. Detalhes: Política de Privacidade publicada na homepage da extensão.
```

---

## Visibility / distribuição

Sugestão para extensão institucional:

- **Visibility:** Unlisted (não listada) ou Private (organização), se a Store permitir — uso interno CBMMG.
- Se precisar ser **Public**, deixe claro na descrição que é ferramenta institucional do CBMMG.

---

## Checklist antes de enviar

- [ ] Site no ar na Netlify (home + privacidade)
- [ ] URLs coladas no painel (sem `SEU-SITE` placeholder)
- [ ] Pacote ZIP da pasta `extention` (sem `venv`, sem secrets extras em arquivos soltos)
- [ ] Ícones 128/48/16 presentes
- [ ] Screenshots da aba “Reset Senha” no SIGPBI
- [ ] Versão do `manifest.json` correta
- [ ] Revisar se o `secret-code` da API não está em repositório público do site (ele NÃO vai nestas páginas)
