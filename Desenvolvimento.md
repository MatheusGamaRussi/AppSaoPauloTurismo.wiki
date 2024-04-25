<h1>Início</h1>
<h2>Tela de Cadastro de usuário</h2>
O começo do desenvolvimento do aplicativo se iniciou a partir da tela de cadastramento de usuário.
<br><br>
Todas as telas foram feitas baseadas nos protótipos de baixa resolução anteriormente apresentados, e não foi diferente para a tela de cadastro. Tirando a questão de fontes e alguns alinhamentos de elementos, a versão final da tela seguiu fielmente o protótipo, bem como não foi implementado a questão de validação e banco de dados, a partir desta tela, todas as ressalvas com relação ao layout e a troca e recebimento de dados são as mesmas.

<h3>Tela</h3>

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Cadastro.png)

<h3>Script</h3>

    import 'package:flutter/material.dart';

    class Cadastro extends StatefulWidget {
      const Cadastro({super.key});
      
      @override
      State<StatefulWidget> createState() {
        return CadastroStates();
      }
    }

    class CadastroStates extends State<Cadastro> {
      @override
      Widget build(BuildContext context) {
        return Scaffold(
          body: Column(
            children: <Widget>[
              Image.network(
                'https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/paulista.jpg'
              ),
              const SizedBox(
                height: 60,
              ),
              const Padding(
                padding: EdgeInsets.only(left: 50, right: 50),
                child: TextField(
                  decoration: InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'Nome de usuário',
                  ),
                ),
              ),
              const SizedBox(
                height: 30,
              ),
              const Padding(
                padding: EdgeInsets.only(left: 50, right: 50),
                child: TextField(
                  decoration: InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'E-mail',
                  ),
                ),
              ),
              const SizedBox(
                height: 30,
              ),
              const Padding(
                padding: EdgeInsets.only(left: 50, right: 50),
                child: TextField(
                  obscureText: true,
                  decoration: InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'Senha',
                  ),
                ),
              ),
              const SizedBox(
                height: 30,
              ),
              Padding(
                padding: const EdgeInsets.only(left: 50, right: 50),
                child: SizedBox(
                  width: getScreenWidth(),
                  height: 60,
                  child: TextButton(
                    onPressed: () {
                      Navigator.pop(context);
                    },
                    style: TextButton.styleFrom(
                      backgroundColor: const Color(0xFF585454),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(5.0),
                      ),
                    ),
                    child: const Text(
                      'Cadastrar',
                      style: TextStyle(
                        color: Color(0xFFd5d5d5),
                        fontWeight: FontWeight.bold,
                        fontSize: 20,
                      ),
                    ),
                  ),
                ),
              ),
            ],
          ),
        );
      }
    }

    double getScreenWidth() {
        // ignore: deprecated_member_use
        return WidgetsBinding.instance.window.physicalSize.width / WidgetsBinding.instance.window.devicePixelRatio;
      }


<h2>Tela de Login do usuário</h2>
Posteriormente, ao concluir a tela de cadastro de usuário, o mais viável foi fazer a tela de Login do usuário.
<br><br>
Ela segue as mesmas medidas da tela de cadastro, esse foi um dos pontos que nos levaram à fazer esta tela. Foi também a partir daqui que a navegação de tela foi implementada. Ao pressionar o botão "Cadastre-se!" na tela de Login, o usuário é redirecionado para a tela de cadastro, que por sua vez, ao clicar no botão "Cadastrar", o usuário volta para a tela de Login, para colocar as suas credenciais, e finalmente obter acesso ao app.

<h3>Tela</h3>

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Login.png)

<h3>Script</h3>

    import 'package:explore_sp/cadastro.dart';
    import 'package:explore_sp/home.dart';
    import 'package:flutter/material.dart';

    class Login extends StatefulWidget {
      const Login({super.key});

      @override
      State<StatefulWidget> createState() {
        return LoginStates();
      }
    }

    class LoginStates extends State<Login> {
      @override
      Widget build(BuildContext context) {
        return Scaffold(
          body: Column(
            children: <Widget>[
              Image.network(
                'https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/paulista.jpg'
              ),
              const SizedBox(
                height: 105,
              ),
              const Padding(
                padding: EdgeInsets.only(left: 50, right: 50),
                child: TextField(
                  decoration: InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'E-mail ou Nome de usuário',
                  ),
                ),
              ),
              const SizedBox(
                height: 30,
              ),
              const Padding(
                padding: EdgeInsets.only(left: 50, right: 50),
                child: TextField(
                  obscureText: true,
                  decoration: InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'Senha',
                  ),
                ),
              ),
              const SizedBox(
                height: 30,
              ),
              Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: <Widget>[
                  SizedBox(
                    width: 175,
                    height: 60,
                    child: TextButton(
                      onPressed: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) => const HomePage()
                          ),
                        );
                      },
                      style: TextButton.styleFrom(
                        backgroundColor: const Color(0xFF585454),
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(5.0),
                        
                        ),
                      ),
                      child: const Text(
                        'Continuar',
                        style: TextStyle(
                          color: Color(0xFFd5d5d5),
                          fontWeight: FontWeight.bold,
                          fontSize: 20,
                        ),
                      ),
                    ),
                  ),
                  const SizedBox(
                    width: 60,
                  ),
                  Column(
                    children: <Widget>[
                      const Text(
                        'Primeira vez aqui?',
                        style: TextStyle(
                          color: Color.fromRGBO(129, 127, 127, 1),
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                      TextButton(
                        onPressed: () {
                          Navigator.push(
                            context,
                            MaterialPageRoute(
                              builder: (context) => const Cadastro()
                            ),
                          );
                        }, 
                        child: const Text(
                          'Cadastre-se!',
                          style: TextStyle(
                            color: Color(0xFF585454),
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      )
                    ],
                  )
                ],
              )
            ],
          ),
        );
      }
    }

    double getScreenWidth() {
        // ignore: deprecated_member_use
        return WidgetsBinding.instance.window.physicalSize.width / WidgetsBinding.instance.window.devicePixelRatio;
      }

<h2>Home</h2>
Por fim, com a tela de cadastro e de Login feitas, foi-se necessário a criação da Homepage do app, que nos apresenta diversas novidades. A começar pelo appBar no topo da página, com um menu hambúrguer, que dará acesso à pagina de locais favoritos assim que ela for feita, bem como um botão de pesquisa, que ainda vai ser implementado.
<br><br>
Ao seguir para o meio até o final da tela, vemos o conteúdo em si, apresentando uma lista de locais com fotos e nomes ainda há ser introduzidos, onde o usuário consegue navegar a partir de um ScrollView. Para cada local, há um botão com um ícone de coração, indicando que o local foi marcado como favorito ou não, bem como um botão com um ícone de marcador de mapa, onde ao clicar nele, o usuário é redirecionado ao seu respectivo endereço.

<h3>Tela</h3>

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Home.png)

<h3>Script</h3>

    import 'package:flutter/material.dart';

    class HomePage extends StatefulWidget{
      const HomePage({super.key});

      @override
      State<StatefulWidget> createState() {
        return HomeStates();
      }
    }

    class HomeStates extends State<HomePage>{
      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            backgroundColor: const Color(0xFF585454),
            actions: [
              IconButton(
                onPressed: () {},
                icon: const Icon(Icons.search),
                color: Colors.white,
              ),
            ]
          ),
          drawer: const NavDrawer(),
          body: SingleChildScrollView(
            child: Center(
              child: Column(
                children: <Widget>[
                  Column(
                    children: <Widget>[
                      Container(
                        width: 350,
                        height: 250,
                        margin: const EdgeInsets.only(top: 60),
                        decoration: BoxDecoration(
                          borderRadius: BorderRadius.circular(25),
                          color: const Color(0xFF929292),
                        ),
                      ),
                      Padding(
                        padding: const EdgeInsets.only(left: 50, right: 50, top: 20),
                        child: Row(
                          children: <Widget>[
                            const Text(
                              "EXEMPLOEXEMPLO",
                              style: TextStyle(
                                fontWeight: FontWeight.bold,
                                fontSize: 18
                              ),
                            ),
                            const SizedBox(
                              width: 105,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () {}, 
                              icon: const Icon(
                                Icons.place,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
                  Column(
                    children: <Widget>[
                      Container(
                        width: 350,
                        height: 250,
                        margin: const EdgeInsets.only(top: 60),
                        decoration: BoxDecoration(
                          borderRadius: BorderRadius.circular(25),
                          color: const Color(0xFF929292),
                        ),
                      ),
                      Padding(
                        padding: const EdgeInsets.only(left: 50, right: 50, top: 20),
                        child: Row(
                          children: <Widget>[
                            const Text(
                              "EXEMPLOEXEMPLO",
                              style: TextStyle(
                                fontWeight: FontWeight.bold,
                                fontSize: 18
                              ),
                            ),
                            const SizedBox(
                              width: 105,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () {}, 
                              icon: const Icon(
                                Icons.place,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
                  Column(
                    children: <Widget>[
                      Container(
                        width: 350,
                        height: 250,
                        margin: const EdgeInsets.only(top: 60),
                        decoration: BoxDecoration(
                          borderRadius: BorderRadius.circular(25),
                          color: const Color(0xFF929292),
                        ),
                      ),
                      Padding(
                        padding: const EdgeInsets.only(left: 50, right: 50, top: 20),
                        child: Row(
                          children: <Widget>[
                            const Text(
                              "EXEMPLOEXEMPLO",
                              style: TextStyle(
                                fontWeight: FontWeight.bold,
                                fontSize: 18
                              ),
                            ),
                            const SizedBox(
                              width: 105,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () {}, 
                              icon: const Icon(
                                Icons.place,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
                  Column(
                    children: <Widget>[
                      Container(
                        width: 350,
                        height: 250,
                        margin: const EdgeInsets.only(top: 60),
                        decoration: BoxDecoration(
                          borderRadius: BorderRadius.circular(25),
                          color: const Color(0xFF929292),
                        ),
                      ),
                      Padding(
                        padding: const EdgeInsets.only(left: 50, right: 50, top: 20),
                        child: Row(
                          children: <Widget>[
                            const Text(
                              "EXEMPLOEXEMPLO",
                              style: TextStyle(
                                fontWeight: FontWeight.bold,
                                fontSize: 18
                              ),
                            ),
                            const SizedBox(
                              width: 105,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () {}, 
                              icon: const Icon(
                                Icons.place,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
                  Column(
                    children: <Widget>[
                      Container(
                        width: 350,
                        height: 250,
                        margin: const EdgeInsets.only(top: 60),
                        decoration: BoxDecoration(
                          borderRadius: BorderRadius.circular(25),
                          color: const Color(0xFF929292),
                        ),
                      ),
                      Padding(
                        padding: const EdgeInsets.only(left: 50, right: 50, top: 20),
                        child: Row(
                          children: <Widget>[
                            const Text(
                              "EXEMPLOEXEMPLO",
                              style: TextStyle(
                                fontWeight: FontWeight.bold,
                                fontSize: 18
                              ),
                            ),
                            const SizedBox(
                              width: 105,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () {}, 
                              icon: const Icon(
                                Icons.place,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
                ],
              ),
            ),
          ),
        );
      }
    }

    class NavDrawer extends StatelessWidget{
      const NavDrawer({super.key});

      @override
      Widget build(BuildContext context) => Drawer(
        child: SingleChildScrollView(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: <Widget>[
              Container(
                width: 30,
                height: 90,
                color: const Color(0xFF585454),
                child: const Center(
                  child: Text(
                    'ExploreSP',
                    style: TextStyle(
                      fontSize: 30,
                      fontWeight: FontWeight.bold,
                      color: Colors.white,
                    ),
                  ),
                ),
              ),
              Padding(
                padding: const EdgeInsets.only(top: 10, bottom: 10),
                child: TextButton(
                  onPressed: () {},
                  child: const Text(
                    'Favoritos',
                    style: TextStyle(
                      fontWeight: FontWeight.bold,
                      fontSize: 15,
                      color: Color(0xFF585454)
                    ),
                  ),
                ),
              ),
            ],
          )
        ),
      );
    }

    class Favorite extends StatefulWidget{
      const Favorite({super.key});

      @override
      State<Favorite> createState() => FavoriteState();
    }

    class FavoriteState extends State<Favorite>{
      // ignore: non_constant_identifier_names
      bool is_favorite = false;

      void toggleButton(){
        setState(() {
          is_favorite = !is_favorite;
        });
      }
      
      @override
      Widget build(BuildContext context) {
        return GestureDetector(
          onTap: toggleButton,
          child: is_favorite
            ? const Icon(
              Icons.favorite,
              color: Colors.red,
            )
            : const Icon(
              Icons.favorite_outline
            ),
        );
      }
    }