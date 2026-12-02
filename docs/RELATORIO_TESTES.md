# Relatório Simplificado de Validação Cruzada — Etapa 2

## 1. Identificação

| Campo | Registro |
|---|---|
| Grupo avaliador | Grupo 01 — Raimundo Dione Álvaro de Araújo; José Marques; Patrícia Rebeca |
| Grupo/projeto avaliado | Repositório `2022006505-sketch/validacao-cruzada-cripto`; o relatório técnico do projeto identifica Maximus Saulo Guerreiro Ferreira como autor individual |
| URL do repositório avaliado | https://github.com/2022006505-sketch/validacao-cruzada-cripto |
| Versão avaliada | Tag `v1.0-entrega`; commit `0a86f4d5a01af284b988925382f07eead31729bf` |
| Ferramenta do avaliador no T08 | `DIONE1000/seguranca-grupo-01`, commit `122efdeae650e7b8beb50cb5b4b4e81484480dfa`, usada apenas para gerar chaves e assinatura de teste |
| Data de execução | 02/12/2026 |

A avaliação do código foi realizada sobre a versão indicada no README, sem alteração dos arquivos de implementação. O relatório e as evidências estão em uma pasta local separada.

## 2. Ambiente e procedimento

Execução em Windows 10 (build 19045), Python 3.14.7, `cryptography` 51.0.0 e `pytest` 9.2.0. As dependências foram instaladas em ambiente virtual temporário por `python -m pip install -r requirements.txt`. Os comandos da CLI seguiram o README. Foram usados apenas documentos fictícios e chaves descartáveis; nenhuma chave privada foi incluída nas evidências.

Para T02, o SHA-256 de `abc` foi comparado com o resultado independente do `Get-FileHash` do PowerShell. Para T03, a própria CLI calculou o hash antes e depois da alteração e comparou o arquivo modificado com o valor original. T04 validou os PEM e o tipo das chaves com `cryptography`. T05–T07 usaram o mesmo documento fictício, alterando um byte ou a chave pública conforme o cenário. T08 usou o mesmo documento para produzir uma assinatura com a ferramenta do grupo avaliador e verificá-la na ferramenta avaliada.

## 3. Resultados

| Teste | Estado | Resultado observado e evidência |
|---|---|---|
| T01 — Instalar e executar conforme README | AP | Ambiente virtual e dependências instalados; a CLI listou os cinco comandos documentados e retornou 0. [Print T01](../evidencias/prints/T01.png); [ambiente](../evidencias/instalacao_ambiente.txt). |
| T02 — SHA-256 conhecido | AP | O valor de `abc` coincidiu com `Get-FileHash`: `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. [Print T02](../evidencias/prints/T02.png); [transcrição](../evidencias/evidencias_T01_T07.txt). |
| T03 — Alterar arquivo e comparar | AP | A CLI calculou hashes distintos antes/depois; `check` apontou divergência e retornou 1. [Print T03](../evidencias/prints/T03.png); [procedimento completo](../evidencias/evidencia_T03_completa.txt). |
| T04 — Gerar chaves Ed25519 | AP | As chaves carregaram como Ed25519; privada PEM PKCS#8 e pública PEM SubjectPublicKeyInfo. [Print T04](../evidencias/prints/T04.png); [saída](../evidencias/evidencias_T01_T07.txt). |
| T05 — Assinar e verificar original | AP | `verify` aceitou o documento original; a assinatura binária tinha 64 bytes. [Print T05](../evidencias/prints/T05.png); [saída](../evidencias/evidencias_T01_T07.txt). |
| T06 — Alterar documento após assinatura | AP | Após acrescentar um byte, `verify` rejeitou a assinatura e retornou 1. [Print T06](../evidencias/prints/T06.png); [saída](../evidencias/evidencias_T01_T07.txt). |
| T07 — Usar outra chave pública | AP | A assinatura foi rejeitada com uma chave pública Ed25519 diferente, retorno 1. [Print T07](../evidencias/prints/T07.png); [saída](../evidencias/evidencias_T01_T07.txt). |
| T08 — Interoperabilidade com ferramenta do avaliador | AP | A ferramenta do avaliador gerou chave Ed25519 e assinatura de 64 bytes; a CLI avaliada verificou a assinatura no mesmo arquivo e retornou 0. [Print T08](../evidencias/prints/T08.png); [registro completo](../evidencias/T08_INTEROPERABILIDADE.txt). |

Como verificação complementar, os seis testes automatizados existentes também passaram (`6 passed`). Esse resultado não substitui a matriz T01–T08; o registro está em [testes_automatizados.txt](../evidencias/testes_automatizados.txt).

## 4. Não conformidades

Não foram observadas não conformidades funcionais ou criptográficas nos oito testes obrigatórios. Não houve teste bloqueado.

## 5. Conclusão técnica

A versão avaliada atendeu aos requisitos verificados: cálculo e comparação de SHA-256, formatos PEM Ed25519, geração e verificação de assinaturas, detecção de alteração, rejeição de chave incompatível e interoperabilidade com a ferramenta do grupo avaliador. No T08, uma assinatura gerada pela ferramenta do avaliador foi aceita pela CLI avaliada, usando o mesmo documento fictício, assinatura binária de 64 bytes e chave pública correspondente.

A classificação final é **Conforme**, pois todos os testes obrigatórios foram aprovados. Como limites técnicos documentados pelo projeto, a chave privada PEM não tem senha, e a aplicação não vincula a chave pública a uma identidade nem fornece certificado, revogação ou carimbo de tempo. Essas limitações não produziram falha nos cenários obrigatórios executados.

O rascunho da Issue exigida pelo enunciado está em `RASCUNHO_ISSUE.md`; ele não foi publicado. Este pacote permanece local, conforme a orientação de não alterar projetos no GitHub.


Atualização: a Issue foi publicada após a redação inicial deste relatório. Ela está disponível em https://github.com/2022006505-sketch/validacao-cruzada-cripto/issues/1. O repositório de entrega do Grupo 01, com relatório e evidências, está em https://github.com/DIONE1000/validacao-cruzada-etapa2.
