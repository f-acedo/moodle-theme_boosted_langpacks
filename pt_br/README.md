# Boosted em português do Brasil

**Boosted: um tema do Moodle para dar a cada site sua própria imagem em minutos**

[English](https://github.com/f-acedo/moodle-theme_boosted/blob/main/readme.md) · [Español](../es/README.md) · [Català](../ca/README.md) · [Français](../fr/README.md) · [Italiano](../it/README.md) · **Português (Brasil)** · [Deutsch](../de/README.md)

Boosted é um tema para o Moodle 4.4 e 4.5, baseado no Boost.

## Créditos

2022-2025 koditik dev team<br>
2026-2027 Fernando Acedo

## Descrição

Permite alterar facilmente as cores, as fontes, o cabeçalho, o rodapé, a página de login e a página principal do site Moodle nas configurações do tema, sem plugins adicionais.

## Recursos

### Geral

É possível escolher entre os dois estilos incluídos, definir a largura da página (de 50% a 100%) e adicionar um favicon próprio e uma imagem de fundo para todo o site, exceto a página de login, que pode ter sua própria imagem. As imagens de fundo não são exibidas em telas com menos de 768 px de largura.

### Cabeçalho e rodapé

É possível alterar as cores do cabeçalho e do rodapé. O rodapé aceita até quatro blocos, ícones de redes sociais e uma nota de rodapé.

### Cores

É possível alterar a cor da marca, a cor de fundo da página e as cores de acessibilidade: borda de foco e texto selecionado.

### Fontes

É possível escolher as fontes e as cores do conteúdo e dos títulos, e o tamanho base do texto. Fontes incluídas: Lato, Lexend Deca, Montserrat, Noto Sans, Open Sans, Oswald, PT Sans, Poppins, Raleway, Roboto e Source Sans Pro.

### Página de login

É possível adicionar uma imagem de fundo e posicionar a caixa de login à esquerda, no centro ou à direita.

### Página principal

É possível adicionar uma imagem de banner com um texto e um botão, e até quatro blocos de informação com qualquer conteúdo HTML: ícones, imagens, vídeo... As listas de cursos são exibidas como cartões.

### Código personalizado

É possível adicionar código SCSS/CSS próprio nas configurações do tema. A aba Estilos mostra um exemplo de títulos, botões e cores com os estilos atuais do tema.

## Histórico de versões

- 1.0.0 Primeira versão para o Moodle 4.0 e posteriores.
- 1.1.0 Corrigidos alguns problemas menores. Melhoradas as descrições das configurações. Compatível com o Moodle 4.2.
- 1.2.0 Corrigido um problema na página do construtor de relatórios e outros problemas menores. Melhoradas as descrições das configurações. Adicionado o pacote de idioma espanhol.
- 1.3.0 Compatível com o Moodle 4.3.
- 1.5.0 Compatível com o Moodle 4.4 e 4.5.

## Requisitos

- Moodle 4.4 ou 4.5
- Boost
- PHP 8.1 a 8.3

## Instalação do tema

1. Ir para *Administração do site > Plugins > Instalador de plugin* e enviar o arquivo zip.
2. Ir para *Administração do site > Aparência > Temas* e selecionar Boosted.
3. Abrir as configurações do Boosted para personalizá-lo.

Para instalar manualmente, descompactar o arquivo na pasta `theme` do Moodle, de modo que o tema fique em `theme/boosted`, e ir para *Administração do site > Notificações*.

## Instalação do português do Brasil

O Boosted inclui somente o inglês. Desde a versão 1.5.0, os outros idiomas são distribuídos como pacotes separados [neste repositório](https://github.com/f-acedo/moodle-theme_boosted_langpacks).

1. Instalar o idioma no Moodle, se ainda não estiver instalado: *Administração do site > Idioma > Pacotes de idiomas*.
2. Copiar a pasta `pt_br` para `theme/boosted/lang/` do Moodle, de modo que o arquivo fique em `theme/boosted/lang/pt_br/theme_boosted.php`.
3. Limpar todos os caches: *Administração do site > Desenvolvimento > Limpar todos os caches*.

Se a atualização do tema substituir a pasta dele, será necessário copiá-la novamente.

## Atualização

As configurações são mantidas. Depois de atualizar para a versão 1.5.0:

- Os blocos de informação acima do número definido nas configurações não são mais exibidos, mesmo que tenham conteúdo.
- A trilha de navegação, os cabeçalhos das atividades e o botão de edição se comportam como no Boost.

## Informar erros

Os erros do tema e da tradução podem ser informados em:<br>
https://github.com/f-acedo/moodle-theme_boosted/issues

## Novidades

As versões mais recentes estão disponíveis em nosso repositório:<br>
https://github.com/f-acedo/moodle-theme_boosted

## Personalização

Para alterar os estilos, o recomendável é usar os campos de SCSS da aba Avançado: eles são mantidos ao atualizar o tema. Os arquivos do tema não devem ser editados diretamente, porque as atualizações os substituem.

## Licenças

### Boosted

GPL v3 (GNU General Public License) - https://www.gnu.org/licenses/gpl-3.0.html

### Font Awesome

O Boosted usa a versão do Font Awesome incluída no Moodle e não traz uma cópia própria.

### Fontes do Google

- Roboto: Apache License 2.0 - https://www.apache.org/licenses/LICENSE-2.0
- Todas as outras fontes: SIL Open Font License 1.1 - https://openfontlicense.org/open-font-license-official-text/
