# Fort Seg Vigilância

Site institucional da Fort Seg Vigilância, de São João da Urtiga (RS).

## Executar localmente

Requer Python 3. Na pasta do projeto, execute:

```sh
python3 -m http.server 4175 --directory dist
```

Abra http://localhost:4175 no navegador.

## Estrutura

- `dist/index.html`: conteúdo e estrutura da página.
- `dist/style.css`: estilos e layout responsivo.
- `dist/app.js`: menu, seleção de ambientes e contato pelo WhatsApp.
- `dist/assets/`: imagens e marcas.
- `.openai/hosting.json`: configuração da hospedagem Sites.

Não há etapa de compilação nem dependências para instalar. Para hospedar em outro serviço estático, publique o conteúdo de `dist`.

## Site

https://fort-seg-vigilancia.vitorguiljerme1.chatgpt.site

O formulário prepara uma mensagem para o WhatsApp; o visitante confere e envia a mensagem no aplicativo.
