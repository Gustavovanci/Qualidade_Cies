# Qualy

**Ambiente digital para gestão de eventos, análise de causas e acompanhamento de ações de melhoria em serviços de saúde.**

> Status: protótipo funcional de portfólio. Não é um sistema oficial, homologado ou endossado por organizações eventualmente citadas no histórico do projeto.

## Visão geral

O Qualy foi concebido para organizar eventos, tarefas e projetos de melhoria em um fluxo visual, conectando cada registro a ferramentas clássicas de qualidade e segurança.

A proposta é reduzir a fragmentação entre o registro do problema, a investigação de causas, o plano de ação e o acompanhamento da melhoria.

## Problema abordado

Em processos de qualidade, é comum encontrar:

- notificações dispersas;
- baixa padronização das análises;
- dificuldade para acompanhar responsáveis e prazos;
- ferramentas de qualidade preenchidas em arquivos separados;
- pouca rastreabilidade entre evento, causa e ação;
- dificuldade para transformar registros em aprendizado organizacional.

## Solução proposta

A plataforma permite trabalhar com eventos, tarefas, projetos e sessões de análise, vinculando-os a ferramentas estruturadas.

### Ferramentas disponíveis

- Diagrama de Ishikawa;
- 5W2H;
- ciclo PDCA;
- FMEA/HFMEA;
- canvas de notas;
- definição e sugestão de causa raiz;
- classificação de gravidade;
- organização por unidade e contexto.

### Classificações contempladas

- evento sem dano;
- dano leve;
- dano moderado;
- dano grave;
- óbito;
- near miss;
- não classificado.

O protótipo também contém regras para apoiar a criação do efeito do Ishikawa a partir do contexto do evento e gerar insights automáticos baseados no peso das causas registradas.

## Tecnologias

- HTML;
- CSS;
- JavaScript modular;
- Firebase Authentication;
- Firebase Realtime Database;
- Phosphor Icons;
- Vercel.

## Fluxo conceitual

```text
Registro do evento, tarefa ou projeto
                ↓
Classificação e contexto
                ↓
Análise com Ishikawa, 5W2H, PDCA ou FMEA
                ↓
Definição de causas e ações
                ↓
Acompanhamento visual e registro do aprendizado
```

## Minha atuação

- entendimento do processo de qualidade;
- desenho do fluxo de organização dos registros;
- definição das ferramentas de análise;
- desenvolvimento da interface;
- integração com Firebase;
- criação de regras para classificação e insights;
- estruturação do protótipo como ambiente de apoio à melhoria contínua.

## Resultados esperados

- centralizar registros e análises;
- melhorar a rastreabilidade;
- padronizar o uso de ferramentas de qualidade;
- apoiar a análise de causas;
- conectar problemas a planos de ação;
- facilitar a gestão visual dos trabalhos de melhoria.

Esses benefícios representam objetivos do protótipo e não resultados institucionais já mensurados.

## Execução local

O projeto está organizado na pasta `qualy-teste`.

Para executar, utilize um servidor local, pois os módulos JavaScript e o Firebase não devem ser carregados diretamente pelo protocolo `file://`.

Exemplo:

```bash
npx serve qualy-teste
```

## Privacidade e segurança

- não utilize eventos reais em demonstrações públicas;
- remova nomes, prontuários e identificadores;
- não publique credenciais administrativas;
- configure regras de segurança do Firebase;
- separe ambientes de desenvolvimento e produção;
- mantenha trilha de auditoria em qualquer uso real;
- realize avaliação institucional, jurídica e de segurança antes de um piloto.

## Próximos passos

- revisar regras de autenticação e autorização;
- documentar o modelo de dados;
- adicionar testes automatizados;
- criar relatórios e indicadores consolidados;
- incluir responsáveis, prazos e alertas;
- aprimorar trilha de auditoria;
- publicar demonstração com dados sintéticos;
- generalizar a identidade visual para apresentação pública.
