# Protótipo e Validação de Interface — IFkeep

Durante o desenvolvimento do **IFkeep**, não foi criado um protótipo interativo separado em ferramenta externa (como Figma ou protótipo clicável). O projeto evoluiu diretamente para a implementação em **React** integrada ao backend em **Node.js** e banco **MySQL**[cite: 5, 11].

## Estudos Visuais Prévios
- Antes de fechar o visual de algumas telas, foram geradas imagens de referência para visualizar como a interface ficaria na prática.
- Essas imagens de concepção visual e as capturas das telas finais estão reunidas na pasta `DOCS/design-iu/`.

## Fluxo Principal Validado na Aplicação
O comportamento das telas e a jornada do estudante foram testados e validados diretamente na aplicação web em funcionamento:
1. **Acesso e autenticação:** tela de login, cadastro e recuperação de acesso via código de segurança[cite: 17, 21].
2. **Painel de matérias:** visualização das disciplinas cadastradas e criação de novas matérias[cite: 21, 22].
3. **Gerenciamento de notas:** criação, edição, fixação, cores, arquivamento (com retenção de 10 dias antes da exclusão automática) e visualização de itens arquivados[cite: 10, 11, 22, 24].

## Referências no Repositório
- **Aplicação web (produção):** https://ifkeep-frontend.onrender.com[cite: 11]
- **Documentação e telas no TCC:** `DOCS/TCC` (Seção 4.1 — *O desenvolvimento da interface (Frontend)*)[cite: 6, 8, 20]
- **Estudos visuais e telas:** `DOCS/DESIGN-UI/`