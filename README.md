# MauiAppHotel

Aplicacao .NET MAUI para simular contratacao de hospedagem em hotel. Desenvolvida no Visual Studio 2022 como projeto de estudo da plataforma .NET MAUI com C# e XAML.

O app permite:
- Selecionar quantidade de adultos e criancas (Stepper)
- Escolher o tipo de suite (Picker)
- Definir check-in e check-out (DatePicker)
- Calcular valor da diaria conforme acomodacao escolhida

## Estrutura do Projeto

MauiAppHotel/
- MauiAppHotel.slnx
- MauiAppHotel/
- MauiAppHotel.csproj
- MauiProgram.cs              - Configuracao do app e fontes
- App.xaml / App.xaml.cs      - Application + lista estatica de quartos
- AppShell.xaml / AppShell.xaml.cs
- MainPage.xaml / MainPage.xaml.cs
- Models/
- Quarto.cs                 - Modelo (Descricao, ValorDiariaAdulto, ValorDiariaCrianca)
- Views/
- ContratacaoHospedagem.xaml / .cs  - Tela principal de reserva
- HospedagemContratada.xaml / .cs   - Tela de confirmacao
- Resources/
- AppIcon/
- Fonts/      (OpenSans, Kalam)
- Images/
- Raw/
- Splash/
- Styles/
- Platforms/
- Android/
- iOS/
- MacCatalyst/
- Windows/

## Como Executar

Abra a solution (MauiAppHotel.slnx) no Visual Studio 2022, selecione um target (Android, Windows, iOS ou MacCatalyst) e pressione F5.

## Status

Projeto em desenvolvimento - funcionalidade principal de contratacao implementada, tela de confirmacao ainda como placeholder.
