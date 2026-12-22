# Observatório do Salário Mínimo Brasileiro

Projeto independente de transparência econômica e cidadania. Compara o salário mínimo nominal vigente com o salário mínimo necessário estimado pelo DIEESE à luz do art. 7º, IV, da Constituição Federal.

A estimativa não equivale ao piso legal e não representa uma decisão judicial.

## Acesse o observatório
[GitHub Pages](https://tasinato.github.io/observatorio-salario-minimo/) · [GitHub Actions](https://github.com/Tasinato/observatorio-salario-minimo/actions)

## Código-fonte
O [projeto-fastapi.zip](projeto-fastapi.zip) contém o código-fonte completo, testes, dados, Dockerfile, documentação e os workflows da estrutura convencional. Esta entrega utiliza um pacote de código versionado; o workflow extrai o pacote em cada execução de CI/CD.

```bash
unzip projeto-fastapi.zip -d observatorio
cd observatorio
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m unittest discover -s tests -v
uvicorn app.main:app --reload
```

API: http://localhost:8000/docs. A hospedagem GitHub Pages é estática; o FastAPI deve ser executado separadamente.

## CI/CD
A CI executa os 12 testes e verifica a sintaxe JavaScript; a CD publica o site somente após sucesso na branch main. A coleta semanal (sexta-feira, 12 UTC) gera um JSON para revisão; não publica automaticamente os dados não revisados.

Fontes: [DIEESE](https://imap.dieese.org.br/analisecestabasica/salarioMinimo.html) · [Constituição](https://www.planalto.gov.br/ccivil_03/constituicao/constituicaocompilado.htm).

Nenhuma chave de API, token pessoal ou dado privado é necessário para o workflow.
