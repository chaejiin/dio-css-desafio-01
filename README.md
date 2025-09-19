# 🚀 Desafio 01: Criando sua primeira Landing Page com HTML e CSS

Este projeto é o resultado do **primeiro desafio da Trilha de CSS da DIO**, que também faz parte do **Bootcamp Ri Happy - Desenvolvimento Front-end do Zero**.  
O objetivo foi construir minha primeira **Landing Page** utilizando **HTML e CSS**, seguindo o protótipo disponibilizado no Figma.

🔗 [Protótipo no Figma](https://www.figma.com/file/3PiokoJj9IhGDnNiWAJbz7/DIO---Desafio-01?node-id=2%3A6)  
📂 [Repositório oficial do desafio](https://github.com/digitalinnovationone/trilha-css-desafio-01)

---

## 🎯 Objetivo do Desafio
Manter a estrutura HTML fornecida e adequar a página conforme o protótipo, usando apenas CSS.  
Durante o processo foram aplicados os seguintes conceitos:

- Fundamentos e propriedades básicas do CSS  
- Unidades de medida relativas e absolutas  
- Estilização de textos e fontes  
- Fundos, gradientes e imagens  
- Box Model e espaçamentos  
- Efeitos visuais e toques finais  

---

## ✍️ Minhas mudanças e aprendizados

### 1. Reset CSS
- Preferi aplicar o reset direto no CSS principal em vez de criar um arquivo separado.  
- O reset é importante para remover estilos padrão dos navegadores (margens, espaçamentos em listas, etc.).

### 2. Seletores

### 3. Estilos de Texto e Fontes
- **color**: cores usando nomes, hexadecimal ou RGBA (com transparência).  
- **font-size**: utilizei `rem` para escalabilidade proporcional.  
  - `rem` → para elementos que devem escalar (fontes, margens, paddings).  
  - `px` → para valores fixos (bordas, sombras).  
- **font-weight**: controle de espessura da fonte (`bold`, `900`).  
- **letter-spacing**: ajuste de espaçamento entre letras.  
- **text-transform**: transformar texto em `uppercase` ou `lowercase`.  
- **text-shadow**: aplicado para dar destaque em alguns textos.  

### 4. Cores e Fundos (Background)
- **background-color**: cores sólidas.  
- **background-image**: aplicado de duas formas:  
  - `url()`: imagens de fundo.  
  - `linear-gradient()`: sobreposição de gradiente, criando contraste e legibilidade.  
- **background-size: cover** → ajusta imagem ao elemento.  
- **background-repeat: no-repeat** → evita repetição da imagem.  
- **background-attachment: fixed** → efeito *parallax*.  

### 5. Box Model (Espaçamento e Tamanho)
- **margin**: centralização com `margin: auto`.  
- **padding**: espaçamento interno.  
- **border**: uso de cores com transparência (`#33A8DB80`).  
- **width/height**: ajuste de dimensões de elementos.  

### 6. Efeitos Visuais (Toques Finais)
- **border-radius**: cantos arredondados (50% para círculos).  
- **box-shadow**: sombras externas e internas (*inset*).  
- **background-clip: text**: gradiente aplicado apenas ao texto.  
- **border-image**: uso de gradiente como borda.  

---

## 🛠️ Ferramentas de Apoio
Além do CSS, utilizei algumas extensões úteis para web design:  
- **ColorZilla** → conta-gotas avançado, seletor de cores, gerador de gradientes.  
- **Page Ruler** → régua para medir elementos em pixels diretamente na página.  

---

## ✅ Conclusão
Esse desafio foi essencial para reforçar minha base em **CSS** e entender melhor conceitos como **tipografia, box model, efeitos visuais e boas práticas de reset**.  
Além disso, pude experimentar extensões que ajudam no dia a dia do desenvolvimento front-end.

---
👨‍💻 Desenvolvido como parte da **Trilha CSS - DIO | Bootcamp Ri Happy**  
