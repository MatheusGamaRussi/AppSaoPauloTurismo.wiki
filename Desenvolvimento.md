<h1>Início</h1>
<h2>Tela de Cadastro de usuário</h2>
O começo do desenvolvimento do aplicativo se iniciou a partir da tela de cadastramento de usuário.
<br><br>
Todas as telas foram feitas baseadas nos protótipos de baixa resolução anteriormente apresentados, e não foi diferente para a tela de cadastro. Tirando a questão de fontes e alguns alinhamentos de elementos, a versão final da tela seguiu fielmente o protótipo, bem como não foi implementado a questão de validação e banco de dados, a partir desta tela, todas as ressalvas com relação ao layout e a troca e recebimento de dados são as mesmas.

<h2>Tela de Login do usuário</h2>
Posteriormente, ao concluir a tela de cadastro de usuário, o mais viável foi fazer a tela de Login do usuário.
<br><br>
Ela segue as mesmas medidas da tela de cadastro, esse foi um dos pontos que nos levaram à fazer esta tela. Foi também a partir daqui que a navegação de tela foi implementada. Ao pressionar o botão "Cadastre-se!" na tela de Login, o usuário é redirecionado para a tela de cadastro, que por sua vez, ao clicar no botão "Cadastrar", o usuário volta para a tela de Login, para colocar as suas credenciais, e finalmente obter acesso ao app.

<h2>Home</h2>
Por fim, com a tela de cadastro e de Login feitas, foi-se necessário a criação da Homepage do app, que nos apresenta diversas novidades. A começar pelo appBar no topo da página, com um menu hambúrguer, que dará acesso à pagina de locais favoritos assim que ela for feita, bem como um botão de pesquisa, que ainda vai ser implementado.
<br><br>
Ao seguir para o meio até o final da tela, vemos o conteúdo em si, apresentando uma lista de locais com fotos e nomes ainda há ser introduzidos, onde o usuário consegue navegar a partir de um ScrollView. Para cada local, há um botão com um ícone de coração, indicando que o local foi marcado como favorito ou não, bem como um botão com um ícone de marcador de mapa, onde ao clicar nele, o usuário é redirecionado ao seu respectivo endereço.