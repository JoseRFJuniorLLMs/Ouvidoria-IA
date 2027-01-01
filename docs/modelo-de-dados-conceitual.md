# Modelo de dados conceitual — Ouvidoria-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/ouvidoria` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura. Modelo conceitual inicial, sem esquema físico.

## Entidades candidatas (a validar)

Derivadas dos módulos do catálogo:

- denúncia, reclamação, solicitação, sugestão e elogio;
- protocolo e acompanhamento;
- anonimato ou identificação conforme canal e legislação;
- classificação, encaminhamento e prazos;
- resposta e avaliação;
- painel de temas e unidades;
- relatórios periódicos;

## Diretrizes

- Identificadores estáveis e histórico de alterações (auditoria).
- Dados pessoais minimizados, com base legal, retenção e controle de acesso (LGPD).
- Referências a outros sistemas por identificador e API, sem duplicar cadastros mestres.
- Estados e transições explícitos para processos com prazo ou decisão administrativa.
- Exportação em formatos abertos quando a informação for pública.

O detalhamento (entidades, atributos, relacionamentos, dicionário de dados) é etapa da validação de escopo, antes da implementação.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
