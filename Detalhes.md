<p>
Esta página terá todo o detalhamento do projeto, desde a sua descrição, até os Widgets que serão utilizados 
</p>

<h1>Descrição</h1>
<p>
O Aplicativo Explore SP funciona como um centro de informações com o que diz respeito à pontos turísticos da cidade de São Paulo.

O usuário da aplicação precisa se cadastrar no aplicativo para poder utilizá-lo. Caso o usuário não possuir um cadastro no aplicativo, ele pode criar um novo, utilizando de seu nome, e-mail e uma senha, e se o usuário já possuir uma conta, ele pode fazer o Log-in, que só precisa do e-mail e senha.

Dentro do aplicativo, o usuário se depara com uma lista de diversos pontos turísticos da cidade de São Paulo, a partir de uma lista que pode ser "scrollada" para cima e para baixo, mostrando os demais pontos turísticos. Os locais são organizados como elementos de uma lista, onde possui seu nome, uma foto do local, avaliação média do local em um sistema de 0-5 estrelas, um botão de "adicionar aos favoritos", que irá salvar este local em uma outra tela, e um pin, onde, se o usuário o clicar, ele é redirecionado para seu aplicativo de mapas preferido, com a localização do local escolhido.

Nesta mesma tela, no topo, há uma barra de pesquisas, que filtrará todo ponto turístico que possuir o termo da pesquisa em seu nome, e apresentará para o usuário na forma de lista, assim como na tela inicial.

Por fim, há a tela de locais favoritos, onde são direcionados todos os locais que o usuário salvou como favorito na tela anterior. Assim como o usuário pode adicionar locais aos favoritos, ele também pode remover locais da aba de favoritos, ao pressionar o mesmo botão de favorito.
</p>
<hr>
<h1>Mapa de navegação de telas</h1>

![Mapa de Navegação](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Mapa%20de%20Navega%C3%A7%C3%A3o.png)

<hr>
<h1>Widgets</h1>

![](https://github.com/MatheusGamaRussi/AppSaoPauloTurismo/blob/main/Images/Mapa%20de%20Widgets.png)

<p>
Em nosso aplicativo, utilizaremos alguns elementos que serão necessários para serem feitas algumas funções para o usuário. Sendo eles:
<ul>
<li><b>Elevated Button:</b> É um botão comum, porém elevado que é o que serve para dar dimensão a um layout.</li>

<li><b>Icon Button:</b> Possui a mesma funcionalidade de um botão comum. O icon Button é composto por uma imagem impressa em um widget que é interativo. O imageButton também faz parte deste tipo de widget.</li>

<li><b>Image:</b> O widget de imagem pode ser classificado de diversas formas, porém estaremos utilizando do image.network e o image.file. As imagens no flutter possuem diversas extensões disponíveis.</li>

<li><b>Edit text:</b> Textfield é um widget para a entrada de texto, podendo ser utilizado junto ao Texto FormField que devolve o Text Field e o integra com um anexo forms.</li>

<li><b>Text:</b> O widget do texto exibe uma sequência de texto com um único estilo.</li>

<li><b>Text Button:</b> No caso da aplicação do Text Button é necessário tornar o texto comum ter uma reação ao toque através de outro widget.</li>
</ul>
<hr>
Em cada tela, temos uma determinada quantidade de cada um desses elementos. E para a aplicação desse elementos, os parâmetros utilizados serão:

Para o ElevatedButton:

      ElevatedButton(
         child: const Text('Click Me'),
         onPressed: () {},
         style: style,
      );


Para o IconButton:

      import 'package:flutter/material.dart';

      /// Flutter code sample for [IconButton].

      void main() {
        runApp(const IconButtonApp());
      }

      class IconButtonApp extends StatelessWidget {
        const IconButtonApp({super.key});

        @override
        Widget build(BuildContext context) {
          return MaterialApp(
            theme: ThemeData(
                colorSchemeSeed: const Color(0xff6750a4), useMaterial3: true),
            title: 'Icon Button Types',
            home: const Scaffold(
              body: ButtonTypesExample(),
            ),
          );
        }
      }

      class ButtonTypesExample extends StatelessWidget {
        const ButtonTypesExample({super.key});

        @override
        Widget build(BuildContext context) {
          return const Padding(
            padding: EdgeInsets.all(4.0),
            child: Row(
              children: <Widget>[
                Spacer(),
                ButtonTypesGroup(enabled: true),
                ButtonTypesGroup(enabled: false),
                Spacer(),
              ],
            ),
          );
        }
      }

      class ButtonTypesGroup extends StatelessWidget {
        const ButtonTypesGroup({super.key, required this.enabled});

        final bool enabled;

        @override
        Widget build(BuildContext context) {
          final VoidCallback? onPressed = enabled ? () {} : null;

          return Padding(
            padding: const EdgeInsets.all(4.0),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: <Widget>[
                IconButton(
                    icon: const Icon(Icons.filter_drama), onPressed: onPressed),

                // Filled icon button
                 IconButton.filled(
                    onPressed: onPressed, icon: const Icon(Icons.filter_drama)),

                // Filled tonal icon button
                IconButton.filledTonal(
                    onPressed: onPressed, icon: const Icon(Icons.filter_drama)),

                // Outlined icon button
                IconButton.outlined(
                    onPressed: onPressed, icon: const Icon(Icons.filter_drama)),
              ],
            ),
          );
        }
      }

Para o Image:

      const Image(
        image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
      )

Para o EditText:

      TextField(
        decoration: InputDecoration(
          border: OutlineInputBorder(),
          hintText: 'Enter a search term',
        ),
      ),

E também:

     TextFormField(
        decoration: const InputDecoration(
          border: UnderlineInputBorder(),
          labelText: 'Enter your username',
        ),
     ),

Para o text, utilizaremos sem o exemplo abaixo com a borda:

      Container(
       width: 100,
        decoration: BoxDecoration(border: Border.all()),
        child: Text(overflow: TextOverflow.ellipsis, 'Hello $_name, how are you?'))

Para o TextButton:

      import 'package:flutter/material.dart';

      /// Flutter code sample for [TextButton].

     void main() {
        runApp(const MaterialApp(home: Home()));
      }

      class SelectableButton extends StatefulWidget {
        const SelectableButton({
          super.key,
          required this.selected,
          this.style,
          required this.onPressed,
          required this.child,
        });

        final bool selected;
        final ButtonStyle? style;
        final VoidCallback? onPressed;
        final Widget child;

        @override
        State<SelectableButton> createState() => _SelectableButtonState();
      }

      class _SelectableButtonState extends State<SelectableButton> {
        late final MaterialStatesController statesController;

        @override
        void initState() {
          super.initState();
          statesController = MaterialStatesController(
              <MaterialState>{if (widget.selected) MaterialState.selected});
        }

        @override
         void didUpdateWidget(SelectableButton oldWidget) {
          super.didUpdateWidget(oldWidget);
          if (widget.selected != oldWidget.selected) {
            statesController.update(MaterialState.selected, widget.selected);
          }
        }

        @override
        Widget build(BuildContext context) {
          return TextButton(
            statesController: statesController,
            style: widget.style,
            onPressed: widget.onPressed,
            child: widget.child,
          );
        }
      }

      class Home extends StatefulWidget {
        const Home({super.key});

        @override
        State<Home> createState() => _HomeState();
      }

      class _HomeState extends State<Home> {
        bool selected = false;

        @override
        Widget build(BuildContext context) {
          return Scaffold(
            body: Center(
              child: SelectableButton(
                selected: selected,
                style: ButtonStyle(
                  foregroundColor: MaterialStateProperty.resolveWith<Color?>(
                    (Set<MaterialState> states) {
                      if (states.contains(MaterialState.selected)) {
                        return Colors.white;
                      }
                      return null; // defer to the defaults
                    },
                  ),
                  backgroundColor: MaterialStateProperty.resolveWith<Color?>(
                    (Set<MaterialState> states) {
                      if (states.contains(MaterialState.selected)) {
                        return Colors.indigo;
                      }
                      return null; // defer to the defaults
                    },
                  ),
                ),
                onPressed: () {
                  setState(() {
                    selected = !selected;
                  });
                },
                child: const Text('toggle selected'),
              ),
            ),
          );
        }
      }
</p>

<hr>
<h1>Ficha Técnica</h1>
<ul>
   <li>Framework: Flutter</li>
   <li>Linguagem de Programação: Dart</li>
   <li>Design: Canva</li>
   <li>Organização e Gerenciamento de Projeto: Milanote</li>
</ul>