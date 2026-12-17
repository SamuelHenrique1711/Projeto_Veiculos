# Loja de Carros do Samuel Henrique — Simulador em Python (POO)

Aplicação interativa de linha de comando em **Python** aplicando conceitos de **Programação Orientada a Objetos (POO)** — como herança, sobrescrita de métodos (`customizar_carro`) e composição/agregação de objetos — para simular a escolha de marca, seleção de modelo e customização de veículos em uma loja de carros.

## Estrutura do Projeto

- `main.py` — Ponto de entrada da aplicação (`main()`), exibe o cabeçalho da loja, instancia as marcas (`BMW`, `Mustang` e `Porsche`), conduz o fluxo interativo no terminal e exibe o resumo final da chave e da modificação aplicada.
- `carro.py` — Define a classe base `Carro` com os atributos `nome` e `modificacao` e o método base `customizar()`.
- `marca_de_veiculos.py` — Define a classe `MarcaDeVeiculos` que armazena o nome da marca e a lista de carros (`adicionar_carro()`), além dos métodos `escolher_carro()` e `customizar_carro()`.
- `bmw.py` — Subclasse de `MarcaDeVeiculos` para a **BMW** (`BMW Série 3`, `BMW X5` e `BMW M4`), sobrescrevendo `customizar_carro()` com as opções de trocar capô ou rodas.
- `mustang.py` — Subclasse de `MarcaDeVeiculos` para o **Mustang** (`Mustang GT`, `Mustang Mach 1` e `Mustang Shelby GT500`), sobrescrevendo `customizar_carro()` com as opções de trocar aerofólio ou escapamento.
- `porsche.py` — Subclasse de `MarcaDeVeiculos` para a **Porsche** (`Porsche 911`, `Porsche Cayman` e `Porsche Macan`), sobrescrevendo `customizar_carro()` com as opções de trocar rodas ou interior.

## Marcas, Modelos e Customizações

- **BMW:** `BMW Série 3`, `BMW X5`, `BMW M4` — Customizações: *Trocar capô* ou *Trocar rodas*.
- **Mustang:** `Mustang GT`, `Mustang Mach 1`, `Mustang Shelby GT500` — Customizações: *Trocar aerofólio* ou *Trocar escapamento*.
- **Porsche:** `Porsche 911`, `Porsche Cayman`, `Porsche Macan` — Customizações: *Trocar rodas* ou *Trocar interior*.

## Pré-requisitos

- **Python 3.x** instalado na máquina.

## Como Obter e Executar o Projeto

### Opção 1: Baixando o `.zip` pelo navegador
1. Na página do repositório no GitHub, clique em **<> Code** e depois em **Download ZIP**.
2. Extraia o arquivo `.zip` em uma pasta no seu computador.
3. Abra o terminal dentro da pasta extraída e execute o script principal abaixo.

### Opção 2: Clonando via Git
```bash
git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
cd SEU-REPOSITORIO
