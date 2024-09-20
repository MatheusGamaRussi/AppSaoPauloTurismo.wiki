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
      final _formKey = GlobalKey<FormState>();

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          body: SingleChildScrollView(
            padding: const EdgeInsets.all(0.0),
            child: CadastroForm(formKey: _formKey),
          ),
        );
      }
    }

    class CadastroForm extends StatelessWidget {
      final GlobalKey<FormState> formKey;

      const CadastroForm({super.key, required this.formKey});

      @override
      Widget build(BuildContext context) {
        return Form(
          key: formKey,
          child: Column(
            children: [
              Image.network(
                'https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/paulista.jpg',
              ),
              const SizedBox(height: 60),
              Padding(
                padding: const EdgeInsets.only(left: 50, right: 50),
                child: TextFormField(
                  decoration: const InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'Nome de usuário',
                  ),
                  validator: (value){
                    if (value == null || value.isEmpty) {
                      return 'Por favor insira um Nome';
                    } return null;
                  },
                ),
              ),
              const SizedBox(height: 30),
              Padding(
                padding: const EdgeInsets.only(left: 50, right: 50),
                child: TextFormField(
                  decoration: const InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'E-mail',
                  ),
                  validator: (value) {
                    RegExp emailRegex = RegExp(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$');
                    if (value == null || value.isEmpty) {
                      return 'Por favor insira um email válido';
                    } else if (!emailRegex.hasMatch(value)) {
                      return 'Email inválido';
                    }
                    return null;
                  },
                ),
              ),
              const SizedBox(height: 30),
              Padding(
                padding: const EdgeInsets.only(left: 50, right: 50),
                child: TextFormField(
                  obscureText: true,
                  decoration: const InputDecoration(
                    border: OutlineInputBorder(
                      borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                    ),
                    filled: true,
                    fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                    labelText: 'Senha',
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Por favor insira uma senha';
                    }
                      return null;
                  },
                ),
              ),
              const SizedBox(height: 30),
              Padding(
                padding: const EdgeInsets.only(left: 50, right: 50),
                child: SizedBox(
                  width: MediaQuery.of(context).size.width, // Corrigido para usar MediaQuery
                  height: 60,
                  child: TextButton(
                    onPressed: () {
                      if (formKey.currentState?.validate() ?? false) {
                        Navigator.pop(context);
                        ScaffoldMessenger.of(context).showSnackBar(
                        const SnackBar(content: Text('Usuário cadastrado com sucesso!')),
                        );
                      }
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
              const SizedBox(height: 12.0),
            ],
          ),
        );
      }
    }


<h2>Tela de Login do usuário</h2>
Posteriormente, ao concluir a tela de cadastro de usuário, o mais viável foi fazer a tela de Login do usuário.
<br><br>
Ela segue as mesmas medidas da tela de cadastro, esse foi um dos pontos que nos levaram a fazer esta tela. Foi também a partir daqui que a navegação de tela foi implementada. Ao pressionar o botão "Cadastre-se!" na tela de Login, o usuário é redirecionado para a tela de cadastro, que por sua vez, ao clicar no botão "Cadastrar", o usuário volta para a tela de Login, para colocar as suas credenciais, e finalmente obter acesso ao app. E ao clicar no botão "Continuar", ele é redirecionado para a Homepage do aplicativo.
<br><br>
O script é bem simples. Sua lógica que precisa ser explicada é quanto à transmissão de dados de uma tela para outra. Basicamente, eu crio uma classe Usuário e coloco como atributo dela, o dado que me interessa ser transmitido, que no caso, é o nome. Em seguida, crio uma variável no script referente ao "nome" da classe Usuário, tendo o nome de "n_usu". Após isto, no widget de TextFormField do nome de usuário, eu faço com que a variável n_usu receba o valor dentro do campo de texto toda vez que ele muda. Finalizando, ao clicar no botão "Continuar", eu crio uma instância da classe Usuário, nomeada de 'usuário", que recebe como parâmetro, o "n_usu" anteriormente declarado no script, para logo em seguida, eu navegar para a Homepage, levando como argumento, a instância "usuário".
<h3>Tela</h3>

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Login.png)

<h3>Script</h3>

    import 'package:explore_sp/cadastro.dart';
    import 'package:flutter/material.dart';
    import 'package:flutter/services.dart';
    import 'package:explore_sp/home.dart';  // Ajuste os imports conforme necessário

    class Usuario {
      final String nome;

      const Usuario(this.nome);
    }

    class Login extends StatefulWidget {
      const Login({super.key});

      @override
      State<Login> createState() => LoginStates();
    }

    class LoginStates extends State<Login> {
      final _formKey = GlobalKey<FormState>();
      String _nUsu = '';

      @override
      void initState() {
        super.initState();
      }

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          body: SingleChildScrollView(
            child: Form(
              key: _formKey,
              child: Column(
                children: <Widget>[
                  Image.network(
                    'https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/paulista.jpg',
                  ),
                  const SizedBox(height: 30),
                  
                  const Center(
                    child: Text(
                      'Login',
                      style: TextStyle(
                        color:  Color(0xFF585454),
                        fontSize: 30.0,
                      ),
                    ),                
                  ),

                  const SizedBox(height: 30),
                  Padding(
                    padding: const EdgeInsets.symmetric(horizontal: 50),
                    child: TextFormField(
                      decoration: const InputDecoration(
                        border: OutlineInputBorder(
                          borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                        ),
                        filled: true,
                        fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                        labelText: 'Nome de usuário',
                      ),
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Por favor insira um Nome';
                        }
                        return null;
                      },
                      onChanged: (value) {
                        setState(() {
                          _nUsu = value;
                        });
                      },
                      inputFormatters: [LengthLimitingTextInputFormatter(50)],
                    ),
                  ),
                  const SizedBox(height: 30),
                  Padding(
                    padding: const EdgeInsets.symmetric(horizontal: 50),
                    child: TextFormField(
                      decoration: const InputDecoration(
                        border: OutlineInputBorder(
                          borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                        ),
                        filled: true,
                        fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                        labelText: 'E-mail',
                      ),
                      validator: (value) {
                        RegExp emailRegex = RegExp(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$');
                        if (value == null || value.isEmpty) {
                          return 'Por favor insira um email válido';
                        } else if (!emailRegex.hasMatch(value)) {
                          return 'Email inválido';
                        }
                        return null;
                      },
                      inputFormatters: [LengthLimitingTextInputFormatter(50)],
                    ),
                  ),

                  const SizedBox(height: 30),
                  Padding(
                    padding: const EdgeInsets.symmetric(horizontal: 50),
                    child: TextFormField(
                      obscureText: true,
                      decoration: const InputDecoration(
                        border: OutlineInputBorder(
                          borderSide: BorderSide(color: Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                        ),
                        filled: true,
                        fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                        labelText: 'Senha',
                      ),
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Por favor insira uma senha';
                        }
                        return null;
                      },
                      inputFormatters: [LengthLimitingTextInputFormatter(50)],
                    ),
                  ),

                  const SizedBox(height: 30),
                  Row(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: <Widget>[
                      SizedBox(
                        width: 175,
                        height: 60,
                        child: TextButton(
                          onPressed: () {
                            if (_formKey.currentState?.validate() ?? false) {
                              Usuario usu = Usuario(_nUsu);
                              Navigator.push(
                                context,
                                MaterialPageRoute(
                                  builder: (context) => const HomePage(),
                                  settings: RouteSettings(arguments: usu),
                                ),
                              );
                            }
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
                      const SizedBox(width: 60),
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
                              Navigator.push(context, MaterialPageRoute(builder: (context) => const Cadastro()));
                            },
                            child: const Text(
                              'Cadastre-se!',
                              style: TextStyle(
                                color: Color(0xFF585454),
                                fontWeight: FontWeight.bold,
                              ),
                            ),                        
                          ),
                        ],
                      ),
                    ],
                  ),
                  const SizedBox(height: 12.0,)
                ],
              ),
            ),
          ),
        );
      }
    }

    double getScreenWidth(BuildContext context) {
      return MediaQuery.of(context).size.width;
    }


<h2>Home</h2>
Com a tela de cadastro e de Login feitas, foi-se necessário a criação da Homepage do app, que nos apresenta diversas novidades. A começar pelo appBar no topo da página, com um menu hambúrguer, que dará acesso à pagina de locais favoritos assim que ela for feita, bem como um botão de pesquisa, que ainda vai ser implementado.
<br><br>
Com a tela de cadastro e de Login feitas, foi-se necessário a criação da Homepage do app, que nos apresenta diversas novidades. A começar pelo appBar no topo da página, com um menu hambúrguer, que dará acesso à pagina de locais favoritos assim que ela for feita, bem como um botão de pesquisa, que há de ser implementado. Logo abaixo, tem um texto que diz "Entrou como:" e depois, o nome que o usuário digitou no formulário de login do qual ele acabou de passar. A lógica por trás é bem simples, eu apenas resgato a instância "usuário" do script de Login, e atribuo no texto, com concatenação, o nome do usuário
<br><br>
Ao seguir para o meio até o final da tela, vemos o conteúdo em si, apresentando uma lista de locais, mostrando uma foto do local, bem como seu nome abaixo, que é um widget de TextButton, que redireciona o usuário para a tela de detalhes do local. O usuário consegue navegar na Homepage a partir de um ScrollView. Para cada local, há um botão com um ícone de coração, indicando que o local foi marcado como favorito ou não, bem como um botão com um ícone de marcador de mapa, onde ao clicar nele, o usuário é redirecionado ao seu respectivo endereço.
<br><br>
A lógica do script, deixando de lado a parte visual do app, funciona de maneira bastante simples. Foi criado uma classe Local que contém os atributos: Nome, Endereço, Caminho da Imagem e Descrição. No script da Homepage, eu importo os dados da classe Local, e depois eu crio 4 variáveis que são referentes às variáveis da classe local, sendo elas: n_local, end_local, path_img_local e desc_local. Descendo um pouco, no widget de TextButton referente à cada local, na propriedade "onPressed", eu atribuo as variáveis anteriormente citadas com os dados do local em questão, crio uma instância da minha classe Local, que recebe como parâmetros, as tais variáveis, e faço uma navegação entre telas, levando como argumento, a instância "local".
<h3>Tela</h3>

![](https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/Home%20(2).png)

<h3>Script</h3>

    import 'package:explore_sp/detalhes_local.dart';
    import 'package:explore_sp/login.dart';
    import 'package:flutter/material.dart';
    import 'package:explore_sp/local.dart';
    import 'package:url_launcher/url_launcher.dart';

    class HomePage extends StatefulWidget {
      const HomePage({super.key});

      @override
      State<StatefulWidget> createState() {
        return HomeStates();
      }
    }

    Future<void> EnviarMaps(String uri_button) async {
      try {
        final Uri url = Uri.parse(uri_button);
          if (!await launchUrl(url)) {
              throw Exception('Could not launch $url');
          }
      } catch (e) {
        print("Deu não ó");
      }
    }


    class HomeStates extends State<HomePage> {
      String n_local = '';
      String end_local = '';
      String path_img_local = '';
      String desc_local = '';

      @override
      void initState() {
        super.initState();
      }

      @override
      Widget build(BuildContext context) {
        final usuario = ModalRoute.of(context)!.settings.arguments as Usuario;

        return Scaffold(
          appBar: AppBar(backgroundColor: const Color(0xFF585454), actions: [
            IconButton(
              onPressed: () {},
              icon: const Icon(Icons.search),
              color: Colors.white,
            ),
          ]),
          drawer: const NavDrawer(),
          body: SingleChildScrollView(
            child: Center(
              child: Column(
                children: <Widget>[
                  Column(
                    children: <Widget>[
                      Padding(
                        padding: const EdgeInsets.all(15),
                        child: Text(
                          "Você entrou como: ${usuario.nome}",
                          textAlign: TextAlign.justify,
                          style: const TextStyle(
                            fontSize: 16,
                          ),
                        ),
                      ),
                      Container(
                        width: 350,
                        height: 250,
                        margin: const EdgeInsets.only(top: 15),
                        decoration: BoxDecoration(
                            borderRadius: BorderRadius.circular(25),
                            image: const DecorationImage(
                              image: AssetImage('assets/img/1-masp.jpg'),
                              fit: BoxFit.cover,
                            )),
                      ),
                      Padding(
                        padding:
                            const EdgeInsets.only(left: 50, right: 50, top: 10),
                        child: Row(
                          children: <Widget>[
                            TextButton(
                              style: TextButton.styleFrom(
                                  foregroundColor: const Color(0xFF585454),
                                  textStyle:
                                      const TextStyle(fontWeight: FontWeight.bold)),
                              child:
                                  const Text('MASP - Museu de Artes de São Paulo'),
                              onPressed: () {
                                n_local = 'MASP - Museu de Artes de São Paulo';
                                end_local =
                                    'Av. Paulista, 1578 - Bela Vista, São Paulo - SP, 01310-200';
                                path_img_local = 'assets/img/1-masp.jpg';
                                desc_local =
                                    'O Museu de Arte de São Paulo (MASP), fundado em 1947, é um dos mais importantes museus de arte da América Latina. Localizado na Avenida Paulista, em São Paulo, destaca-se por seu icônico prédio de vidro e concreto suspenso projetado por Lina Bo Bardi. O MASP abriga uma vasta coleção de obras que abrangem desde o Renascimento até a arte contemporânea, incluindo peças de grandes mestres como Van Gogh, Rembrandt e Portinari.';

                                Local local = Local(
                                    n_local, end_local, path_img_local, desc_local);

                                Navigator.push(
                                  context,
                                  MaterialPageRoute(
                                      builder: (context) => DetalhesLocal(),
                                      settings: RouteSettings(arguments: local)),
                                );
                              },
                            ),
                            const SizedBox(
                              width: 10,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () => EnviarMaps('https://www.google.com.br/maps/place/Museu+de+Arte+de+S%C3%A3o+Paulo+Assis+Chateaubriand/@-23.5614091,-46.6584568,17z/data=!3m1!4b1!4m6!3m5!1s0x94ce59ceb1eb771f:0xe904f6a669744da1!8m2!3d-23.561414!4d-46.6558819!16zL20vMDJfazR2?entry=ttu&g_ep=EgoyMDI0MDkxNi4wIKXMDSoASAFQAw%3D%3D'),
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
                        margin: const EdgeInsets.only(top: 15),
                        decoration: BoxDecoration(
                            borderRadius: BorderRadius.circular(25),
                            image: const DecorationImage(
                              image: AssetImage('assets/img/2-rock.jpg'),
                              fit: BoxFit.cover,
                            )),
                      ),
                      Padding(
                        padding:
                            const EdgeInsets.only(left: 50, right: 50, top: 10),
                        child: Row(
                          children: <Widget>[
                            TextButton(
                              style: TextButton.styleFrom(
                                  foregroundColor: const Color(0xFF585454),
                                  textStyle:
                                      const TextStyle(fontWeight: FontWeight.bold)),
                              child: const Text('Galeria do Rock'),
                              onPressed: () {
                                n_local = 'Galeria do Rock';
                                end_local =
                                    'Av. São João, 439 - República, São Paulo - SP, 01035-000';
                                path_img_local = 'assets/img/2-rock.jpg';
                                desc_local =
                                    'A Galeria do Rock, inaugurada em 1963, é um centro comercial emblemático de São Paulo localizado no centro da cidade. Famosa por sua forte ligação com a cultura jovem e a cena musical, especialmente o rock, a galeria abriga mais de 450 lojas que vendem discos, roupas, acessórios, tatuagens e piercings. É um ponto de encontro vibrante para amantes da música, arte urbana e cultura alternativa.';

                                Local local = Local(
                                    n_local, end_local, path_img_local, desc_local);

                                Navigator.push(
                                  context,
                                  MaterialPageRoute(
                                      builder: (context) => DetalhesLocal(),
                                      settings: RouteSettings(arguments: local)),
                                );
                              },
                            ),
                            const SizedBox(
                              width: 10,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () => EnviarMaps('https://www.google.com.br/maps/place/Galeria+do+Rock/@-23.5435165,-46.6411214,17z/data=!3m1!4b1!4m6!3m5!1s0x94ce58519cff9bc3:0x6aa55e7150be1971!8m2!3d-23.5435214!4d-46.6385411!16s%2Fg%2F122nzgfl?entry=ttu&g_ep=EgoyMDI0MDkxNi4wIKXMDSoASAFQAw%3D%3D'),
                              icon: Icon(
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
                        margin: const EdgeInsets.only(top: 15),
                        decoration: BoxDecoration(
                            borderRadius: BorderRadius.circular(25),
                            image: const DecorationImage(
                              image: AssetImage('assets/img/3-farol.png'),
                              fit: BoxFit.cover,
                            )),
                      ),
                      Padding(
                        padding:
                            const EdgeInsets.only(left: 50, right: 50, top: 10),
                        child: Row(
                          children: <Widget>[
                            TextButton(
                              style: TextButton.styleFrom(
                                  foregroundColor: const Color(0xFF585454),
                                  textStyle:
                                      const TextStyle(fontWeight: FontWeight.bold)),
                              child: const Text('Farol Santander'),
                              onPressed: () {
                                n_local = 'Farol Santander';
                                end_local =
                                    'R. João Brícola, 24 - Centro Histórico de São Paulo, São Paulo - SP, 01014-900';
                                path_img_local = 'assets/img/3-farol.png';
                                desc_local =
                                    'O Farol Santander, inaugurado em 2018, está situado no histórico Edifício Altino Arantes, no centro de São Paulo. Antiga sede do Banespa, o prédio, inspirado no Empire State Building, oferece exposições de arte, um mirante com vista panorâmica da cidade, e espaços culturais e de inovação. Com 35 andares, é um marco arquitetônico e cultural que conecta a história paulistana com o futuro.';

                                Local local = Local(
                                    n_local, end_local, path_img_local, desc_local);

                                Navigator.push(
                                  context,
                                  MaterialPageRoute(
                                      builder: (context) => DetalhesLocal(),
                                      settings: RouteSettings(arguments: local)),
                                );
                              },
                            ),
                            const SizedBox(
                              width: 10,
                            ),
                            const Favorite(),
                            IconButton(
                              onPressed: () => EnviarMaps('https://www.google.com.br/maps/place/Farol+Santander/@-23.5456861,-46.6366109,17z/data=!3m1!4b1!4m6!3m5!1s0x94ce5855009a948d:0xd1203c2a6f62b6a9!8m2!3d-23.545691!4d-46.6340306!16s%2Fg%2F1jky3rlrl?entry=ttu&g_ep=EgoyMDI0MDkxNi4wIKXMDSoASAFQAw%3D%3D'),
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

    class NavDrawer extends StatelessWidget {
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
                  child: Column(
                    children: <Widget>[
                      TextButton(
                        onPressed: () {},
                        child: const Text(
                          'Favoritos',
                          style: TextStyle(
                              fontWeight: FontWeight.bold,
                              fontSize: 15,
                              color: Color(0xFF585454)),
                        ),
                      ),
                    ],
                  ),
                ),
              ],
            )),
          );
    }

    class Favorite extends StatefulWidget {
      const Favorite({super.key});

      @override
      State<Favorite> createState() => FavoriteState();
    }

    class FavoriteState extends State<Favorite> {
      // ignore: non_constant_identifier_names
      bool is_favorite = false;

      void toggleButton() {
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
              : const Icon(Icons.favorite_outline),
        );
      }
    }


<h2>Detalhes dos Locais</h2>
E por fim, após a criação da Homepage, bem como os locais e seus respectivos dados, precisamos criar uma tela de detalhes do local. Ele é composto por 4 elementos principais, a imagem do local em maior tamanho para maior nível de detalhes, em seguida, um bloco mostrando o nome do local juntamente de seu endereço com CEP, e finalizando, uma pequena descrição do local.
<hr><hr>
A lógica por trás do script desta tela é basicamente a mesma explicada anteriormente na tela de Homepage, na parte em que há o recebimento de dados. Eu resgato a instância do local que eu criei e transmiti para essa tela na Homepage, e atribuo os dados em seus respectivos locais, para em seguida, tratar tudo para deixar esteticamente atraente

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Detalhes.png)

<h3>Script</h3>   

         import 'package:explore_sp/local.dart';
         import 'package:flutter/material.dart';
    
    class DetalhesLocal extends StatelessWidget {
      @override
      Widget build(BuildContext context) {
        var local = ModalRoute.of(context)!.settings.arguments as Local;

        return Scaffold(
          appBar: AppBar(backgroundColor: const Color(0xFF585454)),
          body: SingleChildScrollView(
            child: Center(
              child: Column(
                children: <Widget>[
              Container(
                margin: EdgeInsets.all(25),
                width: 500,
                height: 400,
                decoration: BoxDecoration(
                    borderRadius: BorderRadius.circular(25),
                    boxShadow: [
                      BoxShadow(
                        color: Color.fromARGB(255, 0, 0, 0).withOpacity(0.1),
                        spreadRadius: 1,
                        blurRadius: 4,
                        offset: Offset(0, 4))
                    ],
                    image: DecorationImage(
                      image: AssetImage(local.url_foto),
                      fit: BoxFit.cover,
                    )),
              ),
              Container(
                margin:
                    EdgeInsets.only(top: 15, bottom: 15, left: 25, right: 25),
                decoration: BoxDecoration(
                    color: Color.fromARGB(218, 255, 255, 255),
                    borderRadius: BorderRadius.circular(20),
                    boxShadow: [
                      BoxShadow(
                        color: Color.fromARGB(255, 0, 0, 0).withOpacity(0.1),
                        spreadRadius: 1,
                        blurRadius: 4,
                        offset: Offset(0, 4))
                    ]),
                child: Column(
                  children: <Widget>[
                    Padding(
                      padding: const EdgeInsets.all(8.0),
                      child: Text(
                        local.nome,
                        style: const TextStyle(
                          fontSize: 20,
                        ),
                      ),
                    ),
                    Padding(
                      padding:
                          const EdgeInsets.only(bottom: 8, left: 8, right: 8),
                      child: Text(
                        'Localizado em: ${local.endereco}',
                        style: TextStyle(fontSize: 14),
                      ),
                    ),
                  ],
                ),
              ),
              Padding(
                padding: const EdgeInsets.all(25),
                child: Text(
                  local.desc,
                  textAlign: TextAlign.justify,
                ),
              ),
            ],
          ),
            ),
          ),
        );
      }
    }