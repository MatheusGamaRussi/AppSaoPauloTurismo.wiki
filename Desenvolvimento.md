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
Ela segue as mesmas medidas da tela de cadastro, esse foi um dos pontos que nos levaram a fazer esta tela. Foi também a partir daqui que a navegação de tela foi implementada. Ao pressionar o botão "Cadastre-se!" na tela de Login, o usuário é redirecionado para a tela de cadastro, que por sua vez, ao clicar no botão "Cadastrar", o usuário volta para a tela de Login, para colocar as suas credenciais, e finalmente obter acesso ao app. E ao clicar no botão "Continuar", ele é redirecionado para a Homepage do aplicativo.
<br><br>
O script é bem simples. Sua lógica que precisa ser explicada é quanto à transmissão de dados de uma tela para outra. Basicamente, eu crio uma classe Usuário e coloco como atributo dela, o dado que me interessa ser transmitido, que no caso, é o nome. Em seguida, crio uma variável no script referente ao "nome" da classe Usuário, tendo o nome de "n_usu". Após isto, no widget de TextFormField do nome de usuário, eu faço com que a variável n_usu receba o valor dentro do campo de texto toda vez que ele muda. Finalizando, ao clicar no botão "Continuar", eu crio uma instância da classe Usuário, nomeada de 'usuário", que recebe como parâmetro, o "n_usu" anteriormente declarado no script, para logo em seguida, eu navegar para a Homepage, levando como argumento, a instância "usuário".
<h3>Tela</h3>

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Login.png)

<h3>Script</h3>

    import 'package:explore_sp/cadastro.dart';
    import 'package:explore_sp/home.dart';
    import 'package:flutter/material.dart';
    import 'package:flutter/services.dart';

    class Usuario {
      final String nome;

      const Usuario(this.nome);
    }

    class Login extends StatefulWidget {
    const Login({super.key});

      @override
      State<StatefulWidget> createState() {
      return LoginStates();
      }
    }

    class LoginStates extends State<Login> {
      String n_usu = '';

      @override
      void initState() {
        super.initState();
      }

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          body: Column(
            children: <Widget>[
              Image.network(
                  'https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/paulista.jpg'),
                  const SizedBox(
                height: 105,
              ),
              Padding(
                padding: EdgeInsets.only(left: 50, right: 50),
                child: TextFormField(
                decoration: const InputDecoration(
                  border: OutlineInputBorder(
                    borderSide: BorderSide(
                        color:
                            Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                  ),
                  filled: true,
                  fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                  labelText: 'Nome de usuário',
                ),
                onChanged: (value) {
                  n_usu = value;
                },
                inputFormatters: [LengthLimitingTextInputFormatter(50)]),
          ),
          const SizedBox(
            height: 30,
          ),
          Padding(
            padding: EdgeInsets.only(left: 50, right: 50),
            child: TextFormField(
              obscureText: true,
              decoration: const InputDecoration(
                border: OutlineInputBorder(
                  borderSide: BorderSide(
                      color:
                          Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                ),
                filled: true,
                fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                labelText: 'Senha',
              ),
              inputFormatters: [LengthLimitingTextInputFormatter(50)],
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
                    Usuario usu = Usuario(n_usu);

                    Navigator.push(
                      context,
                      MaterialPageRoute(
                          builder: (context) => const HomePage(),
                          settings: RouteSettings(arguments: usu)),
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
                            builder: (context) => const Cadastro()),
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
      return WidgetsBinding.instance.window.physicalSize.width /
      // ignore: deprecated_member_use
      WidgetsBinding.instance.window.devicePixelRatio;
    }

<h2>Home</h2>
Por fim, com a tela de cadastro e de Login feitas, foi-se necessário a criação da Homepage do app, que nos apresenta diversas novidades. A começar pelo appBar no topo da página, com um menu hambúrguer, que dará acesso à pagina de locais favoritos assim que ela for feita, bem como um botão de pesquisa, que ainda vai ser implementado.
<br><br>
Com a tela de cadastro e de Login feitas, foi-se necessário a criação da Homepage do app, que nos apresenta diversas novidades. A começar pelo appBar no topo da página, com um menu hambúrguer, que dará acesso à pagina de locais favoritos assim que ela for feita, bem como um botão de pesquisa, que há de ser implementado. Logo abaixo, tem um texto que diz "Entrou como:" e depois, o nome que o usuário digitou no formulário de login do qual ele acabou de passar. A lógica por trás é bem simples, eu apenas resgato a instância "usuário" do script de Login, e atribuo no texto, com concatenação, o nome do usuário
<br><br>
Ao seguir para o meio até o final da tela, vemos o conteúdo em si, apresentando uma lista de locais, mostrando uma foto do local, bem como seu nome abaixo, que é um widget de TextButton, que redireciona o usuário para a tela de detalhes do local. O usuário consegue navegar na Homepage a partir de um ScrollView. Para cada local, há um botão com um ícone de coração, indicando que o local foi marcado como favorito ou não, bem como um botão com um ícone de marcador de mapa, onde ao clicar nele, o usuário é redirecionado ao seu respectivo endereço.
<br><br>
A lógica do script, deixando de lado a parte visual do app, funciona de maneira bastante simples. Foi criado uma classe Local que contém os atributos: Nome, Endereço, Caminho da Imagem e Descrição. No script da Homepage, eu importo os dados da classe Local, e depois eu crio 4 variáveis que são referentes às variáveis da classe local, sendo elas: n_local, end_local, path_img_local e desc_local. Descendo um pouco, no widget de TextButton referente à cada local, na propriedade "onPressed", eu atribuo as variáveis anteriormente citadas com os dados do local em questão, crio uma instância da minha classe Local, que recebe como parâmetros, as tais variáveis, e faço uma navegação entre telas, levando como argumento, a instância "local".
<h3>Tela</h3>

![](https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/Home%20(2).png)

<h3>Script</h3>

    import 'package:explore_sp/cadastro.dart';
    import 'package:explore_sp/home.dart';
    import 'package:flutter/material.dart';
    import 'package:flutter/services.dart';

    class Usuario {
      final String nome;

      const Usuario(this.nome);
    }

    class Login extends StatefulWidget {
      const Login({super.key});

      @override
      State<StatefulWidget> createState() {
        return LoginStates();
      }
    }

    class LoginStates extends State<Login> {
      String n_usu = '';

      @override
      void initState() {
        super.initState();
          }

      @override
      Widget build(BuildContext context) {
      return Scaffold(
      body: Column(
        children: <Widget>[
          Image.network(
              'https://raw.githubusercontent.com/MatheusGamaRussi/AppSaoPauloTurismo/main/Images/paulista.jpg'),
          const SizedBox(
            height: 105,
          ),
          Padding(
            padding: EdgeInsets.only(left: 50, right: 50),
            child: TextFormField(
                decoration: const InputDecoration(
                  border: OutlineInputBorder(
                    borderSide: BorderSide(
                        color:
                            Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                  ),
                  filled: true,
                  fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                  labelText: 'Nome de usuário',
                ),
                onChanged: (value) {
                  n_usu = value;
                },
                inputFormatters: [LengthLimitingTextInputFormatter(50)]),
          ),
          const SizedBox(
            height: 30,
          ),
          Padding(
            padding: EdgeInsets.only(left: 50, right: 50),
            child: TextFormField(
              obscureText: true,
              decoration: const InputDecoration(
                border: OutlineInputBorder(
                  borderSide: BorderSide(
                      color:
                          Color.fromRGBO(240, 236, 236, 1.0)), // Cor da borda
                ),
                filled: true,
                fillColor: Color.fromRGBO(240, 236, 236, 1.0),
                labelText: 'Senha',
              ),
              inputFormatters: [LengthLimitingTextInputFormatter(50)],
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
                    Usuario usu = Usuario(n_usu);

                    Navigator.push(
                      context,
                      MaterialPageRoute(
                          builder: (context) => const HomePage(),
                          settings: RouteSettings(arguments: usu)),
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
                            builder: (context) => const Cadastro()),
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
      return WidgetsBinding.instance.window.physicalSize.width /
          // ignore: deprecated_member_use
      WidgetsBinding.instance.window.devicePixelRatio;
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