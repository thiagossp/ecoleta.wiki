## 1. Pacotes utilizados
* react-icons;
* react-router-dom
* @types/react-router-dom -D
* leaflet
* react-leaflet
* @types/react-leaflet -D
* axios

## 2. Limpeza do projeto web

### 1. Apagar todos os arquivos que foram criados automaticamente pelo React e que não serão utilizados pelo projeto:
* /
> 1. README.md
* /public
> 1. favicon.ico
> 2. logo192.png
> 3. logo512.png
> 4. manifest.json
> 5. robots.txt 
* /src
> 1. App.tsx
> 2. index.css
> 3. logo.svg
> 4. serviceWorker.ts
> 5. setupTest.ts

### 2. Limpar os arquivos restantes apagando as dependências dos arquivos que foram deletados (ver commit "Dia 3 - Limpeza dos arquivos iniciais")

## 3. Conceitos
* **index.html e div#root**  

* **JSX e TSX:**  
São os arquivos com a extensão *.JSX ou *.TSX e representa o recurso que possibilita utilizar sintaxe XML dentro do JavaScript. Dessa forma é possível criar a estrutura do HTML de forma natural no próprio código JavaScript.

* **Componentes**  
Componentes é o recurso do React que possibilita reaproveitar certas estruturas (componentes) da aplicação em diversas páginas. Por exemplo, o header ou o footer, como geralmente são repetidos em todas as páginas da aplicação é possível cria-los em forma de componentes e apenas aplica-los sempre que necessário e no caso de alterações será necessário alterar apenas o arquivo do próprio componente e todas as páginas onde ele é utilizado serão atualizadas também.  
A explicação mais correta e completa está na própria documentação do [React](https://pt-br.reactjs.org/docs/components-and-props.html)

* **Propriedade**  
As propriedades (props) faz parte dos componentes e permite definir as propriedades dos componentes ao utiliza-los na aplicação. Por exemplo, podemos criar um componente _Button_ para ser utilizado durante toda a aplicação, porém em cada local onde esse componente for utilizado ele terá um texto e uma ação diferente e são essas informações que podemos enviar por meio das propriedades.  
A explicação mais correta e completa está na própria documentação do [React](https://pt-br.reactjs.org/docs/components-and-props.html)

* **Estado e imutabilidade**  

## 4. Contrução do HTML da primeira página
## 5. Configuração da navegação
## 6. Contrução do HTML do formulário
## 7. Integrando mapa no formulário
## 8. Buscando itens de coleta da API  
## 9. Buscando estados e cidades do IBGE  
API do [IBGE](https://servicodados.ibge.gov.br/api/docs/localidades?versao=1)
## 10. Opções para o usuário selecionar uma localidade no mapa
## 11. Carregar a localização atual do usuário no mapa
## 12. Cadastro de pontos de coleta na API
## 13. Mensagem de sucesso