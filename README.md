# Cowboy Orçamentos

Crie orçamentos no Windows, salve o histórico no computador e gere PDFs em formato A4. O cadastro, os cálculos e a exportação funcionam sem internet.

**[Baixar o instalador para Windows x64](https://github.com/goncalves252/cowboy-orcamentos-releases/releases/latest/download/Cowboy-Orcamentos-Setup.exe)**

## Instalar e começar

1. Use Windows 10 ou 11 de 64 bits. Baixe e abra **Cowboy-Orcamentos-Setup.exe**. A instalação vale para a sua conta e dispensa permissões de administrador.
2. Abra **Cowboy Orçamentos** pelo menu Iniciar. Em **Empresa**, cadastre o nome da loja e, se quiser, inclua o logo.
3. Em **Orçamentos**, preencha os itens e selecione a forma de pagamento. Se ainda não tiver definido como receber, mantenha **A combinar**.
4. Em **Desconto**, escolha **R$** ou **%** antes de digitar. Trocar o tipo zera o campo. O percentual aceita até duas casas decimais, como 12,5%. O valor em reais acompanha as alterações dos itens e aparece no PDF.
5. Use **Ctrl + S** para salvar no histórico ou **Salvar PDF** para gerar o documento. O nome sugerido inclui o cliente e o número do orçamento. Você pode alterá-lo antes de salvar.
6. **Imprimir** ou **Ctrl + P** abre uma prévia. Confira as páginas e use **Ajustar à largura** para ampliar. Clique em **Imprimir…** para escolher a impressora, as páginas e as cópias no Windows e confirmar o envio. Cancelar mantém o orçamento no histórico sem enviar a impressão.

A marca-d’água vem ligada por padrão. Ao atualizar da 1.1.2 para a 1.1.3, ela é ativada uma vez. Para desligar, vá a **Empresa**, desmarque **Usar a logo como marca-d’água** e clique em **Salvar empresa**. A prévia, o PDF e a impressão mostram a logo bem clara no centro de cada página e em intensidade normal no cabeçalho. Orçamentos antigos usam a logo que ficou salva neles. Sem logo, a página fica sem marca.

Se já usa a versão portátil 1.0, feche-a antes de instalar. Use a mesma conta do Windows para acessar seus orçamentos anteriores.

## Atualizações

Na aba **Atualizações**, use **Verificar agora** ou mantenha **Verificar automaticamente** ligado. O aplicativo consulta o GitHub ao abrir e a cada seis horas. A instalação depende da sua confirmação. Se houver alterações pendentes, salve-as ou cancele a atualização.

Quando for necessário um novo instalador, escolha **Baixar instalador** e siga as instruções. Para uma instalação manual, use somente o arquivo de instalação acima. O ZIP e o JSON da [versão mais recente](https://github.com/goncalves252/cowboy-orcamentos-releases/releases/latest) são usados pelo atualizador.

## Backup

Seus orçamentos e dados da empresa ficam no computador e são preservados ao desinstalar. Para fazer uma cópia de segurança, feche o aplicativo, pressione **Win + R**, digite `%LOCALAPPDATA%\Cowboy Orcamentos` e copie a pasta para um local seguro.
