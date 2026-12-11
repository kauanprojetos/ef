# Educação Física Evolution

PWA local para organizar estudos, experiências e caminhos profissionais em Educação Física. Inclui roadmaps para: licenciatura/educação física escolar; personal trainer; musculação e condicionamento; treinador esportivo/técnico; promoção da saúde; envelhecimento e grupos especiais; gestão/empreendedorismo fitness; pesquisa e docência superior; esporte adaptado e inclusão.

## Windows
Extraia a pasta, abra um terminal nela e execute `python -m http.server 8000`. Abra `http://localhost:8000` no Chrome ou Edge e use a opção Instalar aplicativo.

## Android
Publique a pasta em hospedagem estática HTTPS gratuita (por exemplo, GitHub Pages), abra o endereço no Chrome e escolha ⋮ > Instalar aplicativo ou Adicionar à tela inicial.

## iPhone
Para instalar e usar offline, publique a pasta em hospedagem estática HTTPS gratuita (por exemplo, GitHub Pages). Abra o endereço no Safari e escolha Compartilhar > Adicionar à Tela de Início. Depois da primeira carga, os arquivos principais ficam em cache.

## Dados
Os registros ficam no armazenamento local do navegador. Windows e iPhone terão dados separados; não há sincronização automática. Exporte backups JSON regularmente. Limpar os dados do navegador pode apagar registros.

## Nota profissional
No Brasil, licenciatura e bacharelado têm formações e campos de atuação distintos. A licenciatura é direcionada à docência na Educação Básica. As trilhas não escolares devem ser conferidas com o projeto pedagógico do curso, legislação e orientações atuais do CONFEF/CREF regional. Atuação clínica, reabilitação e procedimentos de outras profissões não são autorizados por este guia. Estágios e práticas devem respeitar supervisão, habilitação e regras institucionais.


## Calendário 2027 e lembretes

O app inclui calendário de 2027 com feriados nacionais, feriado estadual de São Paulo, datas comemorativas e agendamentos pessoais. É possível cadastrar estudos, provas, treinos e compromissos com horário e antecedência do aviso. Os eventos ficam salvos localmente e entram no backup JSON.

**Notificações:** permita as notificações no navegador. Os lembretes são verificados enquanto o app está aberto e ao retornar para ele. Notificações pontuais com o app totalmente fechado não são garantidas por uma PWA local; para isso seria necessário configurar um serviço de notificações push e um servidor. O calendário também sinaliza pontos facultativos como referências, pois podem depender de portaria, órgão ou município.


## Segurança e limites

- Dados ficam no `localStorage` deste navegador e não são criptografados. Qualquer pessoa com acesso ao perfil desbloqueado do navegador pode ver ou alterar esses dados.
- Importe somente backups que você mesmo exportou ou cuja origem você confia. Os campos importados são validados e textos são escapados antes de entrar na interface.
- Backups podem conter informações pessoais. Guarde-os em local privado e não os publique no repositório.
- Notificações do calendário são verificadas enquanto o aplicativo está aberto ou quando volta ao primeiro plano. Não há garantia de alerta com o aplicativo totalmente fechado; isso exigiria push e infraestrutura adicional.
- Para testar no próprio computador, use `python -m http.server 8000 --bind 127.0.0.1` (Educação Física pode usar `8001`). Isso limita o servidor de desenvolvimento ao próprio computador.
- O servidor Python é apenas para desenvolvimento local. Para instalar como PWA em outros dispositivos, publique por HTTPS.
