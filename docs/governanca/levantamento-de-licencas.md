# Levantamento inicial de licenças

**Status:** proposta para decisão  
**Data:** 22 de julho de 2026  
**Escopo:** conteúdos da base de conhecimento, imagens e diagramas, além de scripts e exemplos de código que venham a ser adicionados.

## Objetivo

Definir um modelo que permita reutilização responsável do material, preserve atribuições necessárias e evite incorporar conteúdo incompatível ou sem autorização.

## Separação recomendada

Este repositório pode conter dois tipos de obra, que não precisam usar a mesma licença:

| Material | Uso típico | Recomenda-se |
| --- | --- | --- |
| Documentação, diagramas e imagens próprias | Procedimentos, políticas, artigos e ilustrações | Uma licença Creative Commons |
| Código, automações e exemplos executáveis | Scripts, módulos e arquivos de configuração | Uma licença de software livre ou permissiva |

Essa separação deixa claros os direitos de reutilização e evita usar uma licença de conteúdo para artefatos de software.

## Opções avaliadas

| Opção | Permite uso comercial | Exige atribuição | Exige compartilhar adaptações na mesma licença | Adequação |
| --- | --- | --- | --- | --- |
| CC BY 4.0 | Sim | Sim | Não | Boa para conteúdo que deve circular amplamente |
| CC BY-SA 4.0 | Sim | Sim | Sim | Boa se adaptações também devem permanecer abertas |
| CC BY-NC 4.0 | Não | Sim | Não | Evitar: “não comercial” é ambíguo e reduz interoperabilidade |
| CC0 1.0 | Sim | Não | Não | Boa para modelos ou exemplos sem necessidade de atribuição |
| MIT | Sim | Preservar aviso | Não | Boa para scripts pequenos e exemplos simples |
| Apache-2.0 | Sim | Preservar aviso | Não | Boa para código; inclui concessão expressa de patentes |
| GPL-3.0-only | Sim | Preservar aviso | Sim, para derivados distribuídos | Só usar quando copyleft forte for uma escolha deliberada |

## Recomendação inicial

Adotar, após aprovação do responsável pelo repositório:

1. **CC BY 4.0** para documentos, diagramas e imagens produzidos internamente.
2. **Apache-2.0** para scripts e exemplos de código, caso esses artefatos sejam publicados para reutilização.
3. Arquivos de terceiros permanecem sob suas licenças originais, com atribuição e aviso de licença junto ao arquivo ou em um registro dedicado.

CC BY 4.0 oferece reutilização ampla com crédito obrigatório. Apache-2.0 é permissiva e acrescenta uma cláusula de patentes útil para software. Se a organização não quiser autorizar reutilização externa, a alternativa apropriada é manter o material proprietário e registrar explicitamente os direitos reservados — e não aplicar Creative Commons por engano.

## Regras para inclusão de material externo

Antes de adicionar um item externo, registre:

- origem (URL ou fornecedor);
- autor ou titular identificado;
- licença e versão;
- requisitos de atribuição, aviso, redistribuição e modificação;
- localização do aviso de licença no repositório;
- responsável pela validação.

Não incorporar conteúdo cujo licenciamento não seja conhecido. Não copiar termos de uso de sites como se fossem uma licença de redistribuição. Para conteúdo de colaboradores, obter autorização compatível com a licença definida antes da publicação.

## Registro de componentes de terceiros

Mantenha um arquivo `THIRD-PARTY-NOTICES.md` quando houver materiais de terceiros. Use este formato:

```markdown
## Nome do material

- Origem: https://exemplo.org/recurso
- Titular: Nome do titular
- Licença: SPDX-ID ou nome e versão
- Arquivos afetados: caminho/para/arquivo
- Atribuição exigida: texto a exibir
- Observações: restrições ou obrigações adicionais
```

## Próximos passos

1. Confirmar se o repositório será público, interno ou compartilhado com terceiros.
2. Validar a recomendação com a área jurídica/compliance, especialmente se houver conteúdo corporativo, contratos ou material de fornecedores.
3. Após a decisão, adicionar os textos completos das licenças escolhidas e atualizar o `README.md`.
4. Criar `THIRD-PARTY-NOTICES.md` no primeiro uso de conteúdo de terceiros.

## Referências oficiais

- [Creative Commons — CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [Creative Commons — CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [Open Source Initiative — MIT License](https://opensource.org/license/mit)
- [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)

> Este levantamento é operacional e não substitui orientação jurídica.
