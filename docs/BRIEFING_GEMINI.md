# Briefing consolidado para Google AI Studio / Gemini
## Motor de Automação Social — Grupo X
**Natureza:** documento de orientação de produto, arquitetura e governança.  
**Status:** decisões consolidadas para orientar a construção; não é autorização de produção nem homologação de segurança.

---

## 1. Missão do produto

Construir uma plataforma independente do Grupo X para orquestrar operações sociais autorizadas, permitindo que uma organização ou profissional prepare uma publicação e selecione destinos sociais compatíveis. O Motor valida autorização, permissões, políticas, limites e disponibilidade de cada destino, executa por conectores oficiais e devolve o resultado individual por plataforma.

O produto deve resolver uma necessidade operacional real: reduzir trabalho repetitivo, organizar publicações multicanal e oferecer rastreabilidade do que foi solicitado, autorizado, executado, recusado ou falhou.

Não prometer automação universal. Cada rede social depende de APIs, permissões, formatos, limites e políticas próprios. Só declarar suporte quando o conector tiver sido implementado e testado.

## 2. Independência e propriedade

- O Motor pertence ao Grupo X e é um produto independente.
- Não é módulo do Gospel X nem extensão de qualquer produto consumidor.
- Gospel X poderá ser o primeiro consumidor/teste de integração, mas não controla a arquitetura nem é dependência do Motor.
- Consumidores futuros podem incluir Gospel X, Axé Connect, PET X, Ark Bible e outros produtos autorizados.
- O desenho deve evitar acoplamento desnecessário a um fornecedor de IA, nuvem ou plataforma social.

## 3. Princípios obrigatórios

1. Multi-tenant desde a fundação, com isolamento efetivo entre organizações.
2. Segurança e autorização verificadas pelo backend; nunca confiar apenas na interface ou em instruções de IA.
3. Inteligência Central limitada a ferramentas internas previamente autorizadas. Não é um chatbot geral, não decide permissões e não recebe segredos.
4. Orquestração determinística para validação, quotas, idempotência, agendamento e despacho.
5. Conectores modulares, preferencialmente por APIs oficiais e em conformidade com os termos das plataformas.
6. Auditoria rastreável e evidências sanitizadas.
7. Falhas, desafios de autenticação, limites e revogações devem ser estados explícitos, não mascarados como sucesso.
8. Nenhuma alteração em produção sem revisão e autorização humana.

## 4. Arquitetura de referência — RFC 001

A arquitetura aprovada está organizada em sete domínios:

1. **Inteligência Central (Control Plane Cognitivo):** interpreta a solicitação e seleciona ferramentas de catálogo fechado; não acessa segredos nem o Cofre diretamente.
2. **Orquestrador:** valida tenant, identidade, permissões, quotas, idempotência e agenda; despacha trabalhos.
3. **Cofre de Sessões:** protege credenciais e sessões sociais com desenho de custódia e criptografia dedicado. Os detalhes operacionais sensíveis devem permanecer em documentação privada e não neste repositório público.
4. **Motor de Execução:** workers isolados/efêmeros e drivers modulares executam ações autorizadas; dados secretos só podem estar disponíveis durante a execução estritamente necessária.
5. **Resiliência:** controla ciclo de vida, limites, circuit breakers, retentativas seguras e estados de sessão.
6. **Engenharia IA / Manutenção Assistida:** IA pode analisar evidências sanitizadas e propor alterações em ambiente/branch isolados; não publica diretamente em produção.
7. **Auditoria Central:** registra solicitações, decisões, ferramentas, execuções, estados, falhas, revogações e aprovações, com proteção contra alteração indevida.

## 5. Decisão ADR-001 — hierarquia de tenants (APROVADA)

Modelo híbrido fixo Tenant + Workspace:

- **Tenant:** organização/entidade contratante e fronteira principal de segurança e isolamento.
- **Workspace:** subdivisão operacional de primeiro nível, sem hierarquia recursiva.
- **Usuário:** identidade humana ou de serviço autorizada.
- Produto consumidor não é automaticamente um tenant.
- RLS por tenant não concede automaticamente acesso irrestrito a todos os workspaces.
- Relações entre registros devem impedir associações cruzadas entre tenants.

Esta decisão é conceitual e orienta a implementação; por si só, não autoriza executar migrations em banco real.

## 6. Decisão ADR-002 — custódia própria de chaves (direção aprovada)

O Grupo X definiu como direção a custódia própria, sem dependência obrigatória de KMS comercial ou serviço externo de auto-unseal. A implementação deve manter material de chave fora do PostgreSQL e separar o plano de controle da custódia do restante da aplicação.

**Limite de publicação:** este briefing não contém parâmetros operacionais, materiais de recuperação, segredos, quóruns, procedimentos de cerimônia, detalhes de implantação ou instruções que permitam operar ou recuperar chaves. Esses itens devem ficar em documentação privada, controlada e revisada.

A direção arquitetural não equivale a homologação de segurança nem autoriza gerar chaves reais, provisionar custódia ou ativar produção.

## 7. Ciclo de vida de sessões

A implementação deve representar explicitamente estados como:

- PENDING_AUTH
- ACTIVE
- CHALLENGE_REQUIRED
- RATE_LIMITED
- EXPIRED
- REVOKED

Revogação local deve bloquear novas leituras e execuções autorizadas. Logout remoto depende das capacidades da plataforma e deve ser tratado separadamente, sem prometer sucesso quando a rede social não confirmar.

## 8. Regras de produto e integração

- O usuário publica/prepara uma vez e escolhe destinos suportados.
- Cada destino tem seu próprio resultado, identificador, horário, falha ou confirmação.
- Não assumir que formatos, mídias, agendamento ou publicação são iguais entre redes.
- Implementar primeiro contratos e testes de conectores; só depois anunciar suporte real.
- Respeitar OAuth, escopos mínimos, políticas, limites de taxa e termos de cada plataforma.
- Não armazenar credenciais em texto claro, logs, relatórios, issues ou repositórios.
- Dados de sessão reais e tokens nunca devem ser usados em testes automatizados.

## 9. Fluxo oficial de construção e revisão — decisão de 02/12/2026

1. Gemini constrói o produto completo no Google AI Studio.
2. Gemini executa testes, verificações e correções internas em ambiente isolado.
3. Ao concluir, Gemini prepara um pacote integral organizado: código, arquivos, migrations, contratos, documentação, testes, evidências, hashes e pendências.
4. O pacote é publicado neste repositório GitHub, em uma entrega versionada e organizada, sem segredos.
5. ChatGPT consulta e revisa o pacote, emitindo um parecer consolidado.
6. O fundador encaminha o parecer à Gemini.
7. Gemini corrige os arquivos originais no ambiente de construção e publica nova versão.
8. Após conferência final e autorização expressa do fundador, poderá ocorrer homologação real e implantação em VPS/Supabase.

**Regra de governança:** Gemini constrói e corrige; GitHub recebe e compartilha a entrega; ChatGPT consulta e revisa; o fundador governa e autoriza.

Não é necessário publicar cada pequeno componente durante a construção. Testes e correções internas continuam sob responsabilidade da Gemini.

## 10. Como a Gemini deve usar este briefing

- Ler este documento antes de alterar o projeto existente.
- Preservar o trabalho já realizado e não reconstruir o produto do zero sem necessidade comprovada.
- Tratar RFC 001, ADR-001 e ADR-002 como decisões consolidadas; não reabrir ou alterar essas decisões silenciosamente.
- Não inventar escopo, conectores, integrações ou resultados de testes.
- Identificar cada ponto como **Decisão Consolidada**, **Implementado com evidência**, **Proposta**, **Pendência**, **Risco** ou **Não verificado**.
- Diferenciar claramente o que existe no código do que está apenas planejado ou descrito.
- Corrigir internamente, testar e documentar antes da entrega integral.
- Não conectar, modificar ou aplicar migrations no Supabase real nesta fase.
- Não solicitar nem inserir credenciais administrativas, chaves reais ou tokens no Google AI Studio ou neste repositório.
- Não fazer deploy nem ativar produção.
- Ao final, entregar manifesto completo de arquivos, hashes, instruções de reprodução dos testes, resultados, limitações conhecidas e lista de pendências.

## 11. Estado anterior informado — ainda requer verificação independente

Em relatos anteriores, a Gemini informou que havia construído uma versão isolada com sete domínios, TypeScript, build e testes automatizados, usando PostgreSQL efêmero/PGlite e credenciais descartáveis de teste. Também informou um inventário de arquivos e uma Migration 001 validada apenas em ambiente isolado.

Esses relatos são **informações declaradas pela ferramenta de construção**, não uma auditoria independente do ChatGPT. O código e as evidências integrais ainda precisam ser disponibilizados e inspecionados neste fluxo. Não considerar qualquer migration aplicada ao Supabase real sem evidência específica e autorização do fundador.

## 12. Critério de conclusão da entrega

A entrega será considerada pronta para revisão quando houver:

- Inventário completo e navegável do projeto.
- Código-fonte e arquivos de configuração necessários, sem segredos.
- Migrations completas, apenas como arquivos para revisão, sem aplicação remota.
- Contratos de APIs e conectores.
- Documentação de arquitetura e decisões.
- Testes automatizados reproduzíveis e seus resultados.
- Evidências sanitizadas, hashes e manifesto.
- Lista explícita de limitações, riscos e pendências.
- Instruções claras para reproduzir a validação em ambiente isolado.

**Nenhuma informação deste documento, isoladamente, constitui aprovação de produção. A autorização final permanece com o fundador.**
