Welcome to the Agenda-Facil-1.0 wiki!

git remote add origin https://github.com/Developeredsuport/Agenda-F-cil-1.0.git
git branch -M main
git push -u origin main



//////////////////////////////Código fonte: Agenda fácil 1.0/////////////////////////////

////////Tela de Login///////////////

unit U_Login;
interface
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, jpeg, ExtCtrls, StdCtrls, Buttons;
type
  TFrmLogin = class(TForm)
    BitBtn1: TBitBtn;
    BitBtn2: TBitBtn;
    BitBtn3: TBitBtn;
    Label1: TLabel;
    Edit1: TEdit;
    Label2: TLabel;
    Edit2: TEdit;
    Image1: TImage;
    procedure BitBtn1Click(Sender: TObject);
    procedure BitBtn3Click(Sender: TObject);
    procedure BitBtn2Click(Sender: TObject);
  private
    { Private declarations }
  public
    { Public declarations }
  end;

var
  FrmLogin: TFrmLogin;
implementation
uses U_Principal;
{$R *.dfm}
procedure TFrmLogin.BitBtn1Click(Sender: TObject);
begin

 if (edit1.Text = 'admin') and (edit2.Text = '123') then
    begin
    FrmPrincipal.ShowModal;
    FrmLogin.close;
end
else
    showmessage('Usuario ou Senha incorreto !');
edit1.Clear;
edit2.Clear;
edit1.SetFocus;
End;

procedure TFrmLogin.BitBtn3Click(Sender: TObject);
begin
Application.Terminate;
end;
procedure TFrmLogin.BitBtn2Click(Sender: TObject);
begin
edit1.Clear;
edit2.Clear;
edit1.SetFocus;
end;

end.


////////Formulário principal/////////////////

unit U_Principal;

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, Menus, ComCtrls, jpeg, StdCtrls, Buttons, ToolWin,
  Grids, Calendar;

type
  TFrmPrincipal = class(TForm)
    MainMenu1: TMainMenu;
    Cadastro1: TMenuItem;
    Agendamento1: TMenuItem;
    I1: TMenuItem;
    Pesquisar1: TMenuItem;
    I2: TMenuItem;
    Fechar1: TMenuItem;
    Pessoas1: TMenuItem;
    N1: TMenuItem;
    Sair1: TMenuItem;
    Image1: TImage;
    stbDatahora: TStatusBar;
    Panel1: TPanel;
    SpeedButton1: TSpeedButton;
    SpeedButton2: TSpeedButton;
    SpeedButton3: TSpeedButton;
    Label1: TLabel;
    Label2: TLabel;
    Timer1: TTimer;
    procedure Agendamento1Click(Sender: TObject);
    procedure Pessoas1Click(Sender: TObject);
    procedure Sair1Click(Sender: TObject);
    procedure Fechar1Click(Sender: TObject);
    procedure FormClose(Sender: TObject; var Action: TCloseAction);
    procedure SpeedButton3Click(Sender: TObject);
    procedure SpeedButton2Click(Sender: TObject);
    procedure SpeedButton1Click(Sender: TObject);
    procedure Timer1Timer(Sender: TObject);
  private
    { Private declarations }
  public
    { Public declarations }

    Function DataStatus:String;
  end;
var
  FrmPrincipal: TFrmPrincipal;
implementation
uses UnitAgenda, Unit1;
{$R *.dfm}

Function TFrmPrincipal.DataStatus:String;
Const
Meses: Array[1..12] of String =
  ('janeiro','Fevereiro','Março','Abril','Maio',
   'junho','julho','Agosto','setembro','outubro','novembro',
   'dezembro');
  Semana: Array [1..7] of string =
  ('Domingo','Segunda-feira','Terça-feira','Quarta-feira','Quinta-feira',
  'Sexta-feira','Sábado');
var
Dia, Mes, Ano, DiaSem: Word;
begin
DecodeDate(Date,Ano,Mes,Dia);
DiaSem:= DayofWeek(Date);
Result:= Semana[DiaSem]+','+InttoStr(Dia)+
'de'+ Meses [Mes]+ 'de' + IntToStr(Ano);
end;
procedure TFrmPrincipal.Agendamento1Click(Sender: TObject);
begin
FORMAgenda.ShowModal;
end;
procedure TFrmPrincipal.Pessoas1Click(Sender: TObject);
begin
ForMPesquisa.Showmodal;
end;

procedure TFrmPrincipal.Sair1Click(Sender: TObject);
begin

if messagedlg('Deseja realmente sair do sistema?',mtConfirmation,[mbYes,mbNo],0) = mrYes then
Application.Terminate;
end;
procedure TFrmPrincipal.Fechar1Click(Sender: TObject);
begin
if messagedlg('Deseja realmente sair do sistema?',mtConfirmation,[mbYes,mbNo],0) = mrYes then
Application.Terminate;
end;

procedure TFrmPrincipal.FormClose(Sender: TObject;
  var Action: TCloseAction);
begin
if messagedlg('Deseja realmente sair do sistema?',mtConfirmation,[mbYes,mbNo],0) = mrNo then
Abort;

end;

procedure TFrmPrincipal.SpeedButton3Click(Sender: TObject);
begin

if messagedlg('Deseja realmente sair do sistema?',mtConfirmation,[mbYes,mbNo],0) = mrYes then
Application.Terminate;
end;
procedure TFrmPrincipal.SpeedButton2Click(Sender: TObject);
begin
ForMPesquisa.Showmodal;
end;
procedure TFrmPrincipal.SpeedButton1Click(Sender: TObject);
begin
FORMAgenda.ShowModal;
end;
procedure TFrmPrincipal.Timer1Timer(Sender: TObject);
begin
stbDataHora.Panels[0].text:=DateToStr(Date); //Transformando a data em String
stbDataHora.Panels[1].text:=TimeToStr(Time); //Transformando a hora em String
stbDataHora.Panels[2].text:=DataStatus;
end;
end.

/////////////////////Formulário Agenda ///////////////////////////////

unit UnitAgenda;

interface

uses
  Windows, Messages, variants, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, DBCtrls, Grids, DBGrids, Db, ExtCtrls, DBTables, Calendar,
  Buttons, Mask, Menus;

type
  TFormAgenda = class(TForm)
    DSTabelaAgenda: TDataSource;
    Panel10: TPanel;
    Panel30: TPanel;
    DBMemo1: TDBMemo;
    Panel4: TPanel;
    Timer2: TTimer;
    DBNavigator1: TDBNavigator;
    Label1: TLabel;
    Edit1: TEdit;
    SpeedButton3: TSpeedButton;
    TabelaAgenda: TTable;
    TabelaAgendaCont: TAutoIncField;
    TabelaAgendaNome: TStringField;
    TabelaAgendaData: TDateField;
    TabelaAgendaFone: TStringField;
    TabelaAgendaEmail: TStringField;
    TabelaAgendaAssunto: TMemoField;
    TabelaAgendaHora: TTimeField;
    DBGrid1: TDBGrid;
    Panel1: TPanel;
    SpeedButton4: TSpeedButton;
    SpeedButton5: TSpeedButton;
    ScrollBar3: TScrollBar;
    ScrollBar1: TScrollBar;
    Panel2: TPanel;
    ScrollBar2: TScrollBar;
    Panel3: TPanel;
    Calendar1: TCalendar;
    Panel7: TPanel;
    procedure ScrollBar1Change(Sender: TObject);
    procedure ScrollBar2Change(Sender: TObject);
    procedure ScrollBar3Change(Sender: TObject);
    procedure FormCreate(Sender: TObject);
    procedure SpeedButton1Click(Sender: TObject);
    procedure SpeedButton2Click(Sender: TObject);
    procedure Timer1Timer(Sender: TObject);
    procedure Timer2Timer(Sender: TObject);
    procedure Edit1Change(Sender: TObject);
    procedure SpeedButton3Click(Sender: TObject);
    procedure FormClose(Sender: TObject; var Action: TCloseAction);
  private
    { Private declarations }
  public
    { Public declarations }
  end;
var
  FormAgenda: TFormAgenda;
implementation
uses Unit1;
{$R *.DFM}
procedure TFormAgenda.ScrollBar1Change(Sender: TObject);
begin
     if ScrollBar1.Position=1 Then
      Panel2.Caption:='Janeiro'
     Else if ScrollBar1.Position=2 Then
      Panel2.Caption:='Fevereiro'
     Else if ScrollBar1.Position=3 Then
      Panel2.Caption:='Março'
     Else if ScrollBar1.Position=4 Then
      Panel2.Caption:='Abril'
     Else if ScrollBar1.Position= 5 Then
      Panel2.Caption:='Maio'
     Else if ScrollBar1.Position=6 Then
      Panel2.Caption:='Junho'
     Else if ScrollBar1.Position=7 Then
      Panel2.Caption:='Julho'
     Else if ScrollBar1.Position=8 Then
      Panel2.Caption:='Agosto'
     Else if ScrollBar1.Position=9 Then
      Panel2.Caption:='Setembro'
     Else if ScrollBar1.Position=10 Then
      Panel2.Caption:='Outubro'
     Else if ScrollBar1.Position=11 Then
      Panel2.Caption:='Novembro'
     Else if ScrollBar1.Position=12 Then
      Panel2.Caption:='Dezembro';
     if ScrollBar1.Position=13 Then begin
      ScrollBar1.Position:=1;
       Panel3.Caption:=FloatToStr(StrToFloat(Panel3.Caption)+1);
        end;
     if ScrollBar1.Position=0 Then begin
      ScrollBar1.Position:=12;
       Panel3.Caption:=FloatToStr(StrToFloat(Panel3.Caption)-1);
        end;
     Calendar1.Month:=ScrollBar1.Position;
   Calendar1.Year:=StrToInt(Panel3.Caption);
nd;
procedure TFormAgenda.ScrollBar2Change(Sender: TObject);
begin
     Panel3.Caption:=FloatToStr(StrToFloat(Panel3.Caption)-1);
     Calendar1.Year:=StrToInt(Panel3.Caption);
end;
procedure TFormAgenda.ScrollBar3Change(Sender: TObject);
begin
     Panel3.Caption:=FloatToStr(StrToFloat(Panel3.Caption)+1);
      Calendar1.Year:=StrToInt(Panel3.Caption);
end;
procedure TFormAgenda.FormCreate(Sender: TObject);
begin
     Panel3.Caption:=FormatDateTime ('mmmm', Date);
      Panel3.Caption:=FormatDateTime ('yyyy', Date);
end;
procedure TFormAgenda.SpeedButton1Click(Sender: TObject);
begin
     TabelaAgenda.Insert;
      TabelaAgenda['Data']:=(IntToStr(Calendar1.Day)+'/'+ IntToStr(Calendar1.Month)+'/'+IntToStr(Calendar1.Year));;
       DBGrid1.SetFocus;
        DBGrid1.SelectedIndex:=1;
end;

procedure TFormAgenda.SpeedButton2Click(Sender: TObject);

begin
  if TabelaAgenda['nome']<>null Then begin
   case MessageDLG ('Deseja apagar o registro? ', MtConfirmation, [MBYes, MBNo],0) of
    IdYes:TabelaAgenda.Delete;
end;
end else
 ShowMessage ('não há registro a ser apagado');
end;
procedure TFormAgenda.Timer1Timer(Sender: TObject);
begin
   Panel7.Caption:=FormatDateTime ('mmmm',Date);
    Panel3.Caption:=FormatDateTime ('yyyy',Date);
     Panel7.Caption:='Hoje: ' + DateTimeToStr(now);

     if Panel1.Caption='janeiro' Then
     ScrollBar1.Position:=1
     Else if Panel1.Caption='fevereiro' Then
       ScrollBar1.Position:=2
     Else if Panel1.Caption='março' Then
       ScrollBar1.Position:=3
     Else if Panel1.Caption='abril' Then
      ScrollBar1.Position:=4
     Else if Panel1.Caption='maio' Then
       ScrollBar1.Position:= 5
     Else if Panel1.Caption='junho' Then
       ScrollBar1.Position:=6
     Else if Panel1.Caption='julho' Then
       ScrollBar1.Position:=7
     Else if Panel1.Caption='agosto' Then
       ScrollBar1.Position:=8
     Else if Panel1.Caption='setembro'Then
       ScrollBar1.Position:=9
     Else if Panel1.Caption='outubro' Then
       ScrollBar1.Position:=10
     Else if Panel1.Caption='novembro'Then
       ScrollBar1.Position:=11
     Else if Panel1.Caption='dezembro'Then
      ScrollBar1.Position:=12 ;
end;
procedure TFormAgenda.Timer2Timer(Sender: TObject);
begin
     Panel7.Caption:='Hoje: ' + DateTimeToStr(now);
end;

procedure TFormAgenda.Edit1Change(Sender: TObject);
begin
    TabelaAgenda.IndexFieldNames:='Nome';
     TabelaAgenda.FindNearest ([Edit1.Text]);
end;

procedure TFormAgenda.SpeedButton3Click(Sender: TObject);
begin
     FormPesquisa.Show;
end;

procedure TFormAgenda.FormClose(Sender: TObject; var Action: TCloseAction);
begin
if messagedlg('Deseja sair da tela de agendamento?',mtConfirmation,[mbYes,mbNo],0) = mrNo then
Abort;
end;
end.

////////////////////Formulário Pesquisa////////////////////////////
unit Unit1;
interface
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, Mask, Db, DBTables, Grids, DBGrids, ExtCtrls;
type
  TFormPesquisa = class(TForm)
    Panel1: TPanel;
    TabelaPesquisa: TTable;
    DSTabelaPesquisa: TDataSource;
    RadioButton1: TRadioButton;
    RadioButton2: TRadioButton;
    RadioButton3: TRadioButton;
    RadioButton4: TRadioButton;
    GroupBox1: TGroupBox;
    Label1: TLabel;
    MaskEdit1: TMaskEdit;
    MaskEdit2: TMaskEdit;
    GroupBox2: TGroupBox;
    Label2: TLabel;
    MaskEdit3: TMaskEdit;
    MaskEdit4: TMaskEdit;
    DBGrid1: TDBGrid;
    procedure FormCreate(Sender: TObject);
    procedure RadioButton1Click(Sender: TObject);
    procedure RadioButton3Click(Sender: TObject);
    procedure RadioButton4Click(Sender: TObject);
    procedure MaskEdit1KeyDown(Sender: TObject; var Key: Word;
      Shift: TShiftState);
    procedure MaskEdit3KeyDown(Sender: TObject; var Key: Word;
      Shift: TShiftState);
    procedure MaskEdit2KeyDown(Sender: TObject; var Key: Word;
      Shift: TShiftState);
    procedure MaskEdit4KeyDown(Sender: TObject; var Key: Word;
      Shift: TShiftState);
    procedure RadioButton2Click(Sender: TObject);
    procedure RadioButton2MouseDown(Sender: TObject; Button: TMouseButton;
      Shift: TShiftState; X, Y: Integer);
    procedure FormClose(Sender: TObject; var Action: TCloseAction);
  private
    { Private declarations }
  public
    { Public declarations }
  end;
var
  FormPesquisa: TFormPesquisa;

implementation

{$R *.DFM}

procedure TFormPesquisa.FormCreate(Sender: TObject);
begin
     TabelaPesquisa.cancelRange;
end;

procedure TFormPesquisa.RadioButton1Click(Sender: TObject);
begin
     GroupBox1.Hide;
     GroupBox2.Hide;
     TabelaPesquisa.CancelRange;
end;

procedure TFormPesquisa.RadioButton3Click(Sender: TObject);
begin
     Groupbox1.Show;
      GroupBox2.Hide;
       MaskEdit1.SetFocus;
end;

procedure TFormPesquisa.RadioButton4Click(Sender: TObject);
begin
     Groupbox2.Show;
      GroupBox1.Hide;
       MaskEdit3.SetFocus;      
end;

procedure TFormPesquisa.MaskEdit1KeyDown(Sender: TObject; var Key: Word;
  Shift: TShiftState);
begin
     if key=13 then MaskEdit2.SetFocus;
end;

procedure TFormPesquisa.MaskEdit3KeyDown(Sender: TObject; var Key: Word;
  Shift: TShiftState);
begin
     if key=13 then MaskEdit4.SetFocus;
end;

procedure TFormPesquisa.MaskEdit2KeyDown(Sender: TObject; var Key: Word;
  Shift: TShiftState);
begin
     if key=13 then
      if (MaskEdit1.Text<>'  /  /    ') and (MaskEdit2.Text<>'  /  /    ') then begin
       TabelaPesquisa.IndexName:='byData';
        TabelaPesquisa.SetRange([MaskEdit1.Text], [MaskEdit2.Text]);
end;
end;
procedure TFormPesquisa.MaskEdit4KeyDown(Sender: TObject; var Key: Word;
  Shift: TShiftState);
begin
     if key=13 then
      if (MaskEdit3.Text<>'  :  :  ') and (MaskEdit4.Text<>'  :  :  ') Then begin
       TabelaPesquisa.IndexName:='byHora';
        TabelaPesquisa.SetRange([MaskEdit3.Text], [MaskEdit4.Text]);
end;
end;
procedure TFormPesquisa.RadioButton2Click(Sender: TObject);
begin
     GroupBox1.Hide;
     GroupBox2.Hide;
end;

procedure TFormPesquisa.RadioButton2MouseDown(Sender: TObject;
  Button: TMouseButton; Shift: TShiftState; X, Y: Integer);
  Var
  LocNome:String;
  begin
     LocNome:=InputBox ('Localizar', 'Entre com o nome:', '');
      TabelaPesquisa.IndexName:='byNome';
       TabelaPesquisa.SetRange([LocNome], [LocNome]);
end;
procedure TFormPesquisa.FormClose(Sender: TObject;
  var Action: TCloseAction);
begin
if messagedlg('Deseja fechar a tela de consulta de agendamento?',mtConfirmation,[mbYes,mbNo],0) = mrNo then
Abort;
end;
end.

