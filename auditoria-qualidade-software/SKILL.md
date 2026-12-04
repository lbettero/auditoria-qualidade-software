---
name: auditoria-qualidade-software
description: Audita a qualidade de código em repositórios e diffs, com evidências sobre modularidade, conformidade com padrões da stack e do projeto, hardcoding e marcas explícitas de geração por IA. Use quando pedirem auditoria de qualidade, revisão de arquitetura ou correção dos achados dessa auditoria.
metadata:
  version: "1.0.1"
---

# Auditoria de qualidade de software

## Escopo e evidências

- Use o escopo solicitado. Em revisão de diff, percorra os pontos de entrada, os consumidores e os testes relacionados para avaliar o impacto e distinguir regressões de problemas preexistentes.
- Leia as instruções do repositório, os manifestos, as configurações de lint, formatação e análise estática, e os fluxos de CI. Identifique a stack e suas versões. Quando precisar confirmar um padrão externo, use a documentação oficial da versão aplicável. Identifique a origem de cada regra e separe requisitos verificáveis de preferências.
- Execute as verificações já adotadas pelo projeto quando estiverem disponíveis. Registre o resultado e as limitações. Confirme manualmente os achados de buscas textuais e ferramentas automáticas no contexto de uso.

## Critérios obrigatórios

### Modularidade e padrões

- Verifique responsabilidades coesas, fronteiras de módulos, direção das dependências, ciclos, acoplamento e duplicação de regras. Percorra um fluxo real para identificar regras espalhadas, acesso indevido entre camadas ou abstrações que apenas repassam chamadas.
- Compare com as convenções da stack e do projeto para organização, nomes, interfaces, tratamento de erros, tipos e testes. Priorize desvios com efeito demonstrável na correção, manutenção ou capacidade de testar. Cite a regra concreta quando alegar desconformidade.

### Proibição de hardcoding

- Registre toda ocorrência confirmada de hardcoding, inclusive em testes, scripts e infraestrutura dentro do escopo. Considere hardcoding qualquer configuração, dado variável, regra de negócio ou decisão operacional embutida no código, inclusive em constantes locais, valores padrão, fallbacks e dados duplicados.
- Examine credenciais, endereços de serviços, caminhos dependentes de máquina, IDs, dados de teste dependentes de ambiente, textos traduzíveis, limites, timeouts, flags e mapeamentos. Identifique a fonte de verdade adequada, como configuração validada, armazenamento de segredos, catálogo de mensagens, entrada explícita, política de domínio ou fixture isolada. Mover o valor para uma constante ou introduzir um fallback fixo mantém o problema se a decisão continuar embutida.
- Classifique cada literal pela sua função. Sintaxe, invariantes genuínas de um contrato e expectativas fixas que descrevem um cenário de teste pertencem à implementação ou à especificação desse cenário. Confirme o contrato ou a finalidade da fixture antes de descartar um candidato. Preserve a redação do achado sem expor valores secretos.

### Marcas explícitas de geração por IA

- Procure no material versionado por assinaturas, cabeçalhos, comentários, documentação e metadados que atribuam expressamente a geração do código a uma IA ou incluam resíduos de prompts e respostas. Verifique o contexto para distinguir marcas de autoria de referências legítimas a ferramentas e funcionalidades do produto.
- Se o usuário pedir saneamento ou correção, remova as marcas dispensáveis no material editável. Preserve conteúdo técnico útil, atribuições e avisos obrigatórios, licenças, avisos de geração necessários ao build e registros de proveniência exigidos. Se uma marca for obrigatória, informe a regra aplicável.
- Fundamente achados em marcas observáveis. Estilo, formatação, nomes e padrões de código são insuficientes para atribuir autoria. Mantenha o histórico Git e registros externos fora da limpeza.

## Entrega

- Ordene os achados por gravidade. Para cada um, informe arquivo e linha, evidência, regra ou critério, impacto e correção específica. Agrupe ocorrências com a mesma causa e indique os locais afetados. Separe suspeitas pendentes de confirmação dos achados comprovados.
- Em modo de auditoria, entregue os achados e as verificações executadas. Quando houver pedido de correção ou saneamento, faça alterações focadas, preserve o comportamento contratado e execute novamente as verificações relevantes. Relate o que foi corrigido e o que ficou pendente.

## Autoria e fontes

- Autoria original e manutenção sem declaração identificada na documentação disponível.
- O [padrão editorial](https://github.com/lbettero/padronizar-skills/tree/v1.0.1) orientou esta revisão, preparada com o Codex.
- Esta edição pública de portfólio parte da skill de HumanitasTech. Edição pública preparada com o Codex.
