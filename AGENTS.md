# Instruções para agentes de IA — Marvel Quality Engineering

## Escopo e contexto
- Preserve a separação entre API GraphQL e UI Marvel Rivals: não há integração comprovada.
- Leia README.md, docs/architecture.md e docs/ai-usage.md antes de alterar a suíte.
- Revise código e PRs existentes; não duplique cenários. Trabalhe em PRs pequenos, com documentação em português.

## Playwright e TypeScript
- Priorize getByRole com nome acessível, getByLabel e getByPlaceholder; use identificadores estáveis quando disponíveis.
- Não introduza XPath, classes de apresentação ou seletores posicionais sem justificativa verificável. Em aplicação externa, registre a limitação e preserve alternativas estáveis; não invente atributos.
- Centralize locators e interações reutilizáveis em Page Objects; mantenha asserções de negócio legíveis nos testes.
- Não use waitForTimeout para sincronização. Prefira auto-waiting, asserções com retry e expect.poll.
- Não amplie o uso de force: true. A exceção existente em HeroesPage.openHeroSelector é documentada em docs/ai-usage.md; reavalie com evidência antes de alterar.
- Valide o resultado funcional esperado, não apenas visibilidade ou sucesso HTTP. Inclua cenários negativos quando pertinentes e não enfraqueça asserções para obter CI verde.
- Para dados mutáveis, use identificadores únicos (por exemplo UUID), fixtures isoladas e cleanup; dados fixos de referência somente quando determinísticos e não compartilharem estado mutável.
- Não oculte flakiness aumentando retries. Investigue a causa e registre evidências.
- Preserve known issues e baselines de acessibilidade; não transforme falhas esperadas em aprovação funcional.

## API, segurança e arquitetura
- Preserve separação de responsabilidades, contratos, validações negativas e limites de carga autorizados.
- Nunca versione tokens, credenciais ou dados pessoais. Não exponha secrets em logs.
- Não invente resultados, integrações, dados ou evidências.

## Revisão e validação
- Execute npm ci, npx tsc --noEmit e os testes relevantes em ui-tests; preserve a estratégia cross-browser existente.
- Verifique o workflow .github/workflows/quality-gate.yml e registre resultados reais. Se não for possível executar, declare a limitação.
- Antes de solicitar merge, revise diff, duplicidade, locators, sincronização, asserções, isolamento, segurança e evidências. Não aprove CI falhando.
- Estas instruções são regras de revisão, não um lint automatizado; não declare enforcement automático sem implementá-lo e validá-lo.
