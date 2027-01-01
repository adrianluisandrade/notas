# Meu primeiro código HTML5

Aperte Win+E para abrir o explorer com muita mais facilidade.
<br>
Pasta estudos -> html-css -> exercicios -> ex001 vamos criar um arquivo dentro VScode chamado index.html
<br>
Ao colocar o nome de todos os arquivos tem que ser: minúsculas, sem espaço, e tem que ter ".html" no final.
<br>
Apenas dar enter e vai criar o arquivo
<br>
Todo código base existe no HTML5
<br>
Para criar automaticamente o código base apenas digite um "!" e esperar 1 ou 2 segundos e depois só apertar enter.
<br>
Código base:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>

</body>
</html>
```
Explicando cada linha
```html
<!DOCTYPE html>
````
Informa que é um documento de HTML5, a versão mais atualizada.
```html
<html lang="en">
```
É uma tag, tem um paramêtro "lang" que indica o idioma que o meu site vai ser. O meu site vai ser brasileiro. ou seja. Troque o "en" para "pt-br":
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>

</body>
</html>
```
Toda tag html inicia com <html> e fecha com </html> e dentro da área <html> existem apenas 2 áreas. head de cabeça e a área body de corpo.
<br>
A área head é onde fica as configurações de seu site.
<br>
A área body é a área de conteúdo de tudo do seu site.
```html
    <meta charset="UTF-8">
```
O conjunto de caracteres charset para UTF-8, UTF-8 significa um padrão de caracteres que suporta acentuação. Se não colocar essa linha, o seu site vai ter problemas com acentuações
```html
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
```
Isso significa a tela do site vai ocupar todo o espaço disponível do seu navegador. Então o body vai ter uma escala de 1.0, vai ficar ocupando toda a área disponível do body
```html
    <title>Document</title>
```
Aqui é o título do site, vou colocar "Meu primeiro exercicio".
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu primeiro exercicio</title>
</head>
<body>

</body>
</html>
```
Aqui no corpo eu vou colocar algumas tags de conteúdo
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu primeiro exercicio</title>
</head>
<body>
    <h1>Olá, mundo!</h1>
    <hr>
    <p>Esse é o meu primeiro documento HTML! Estou muito feliz!</p>
    <p>Este é um momento único! Estou criando um site!</p>
</body>
</html>
```
h1 é o título principal.
<br>
p é um parágrafo