# Gestão de Férias CGB

Aplicativo estático para GitHub Pages com banco de dados e autenticação no projeto Supabase **Gestão de Férias CGB**. O HTML contém apenas a chave pública do aplicativo. Não envie senhas, cópias de segurança, listas de funcionários ou chaves administrativas para o repositório.

## Atualizar o projeto na Vercel

Extraia o ZIP. No repositório Gest-o-de-F-rias, envie os arquivos para a raiz da branch main. Mantenha o nome e o conteúdo do arquivo google6de8f85ccfa71aa8.html para a verificação do Google Search Console. A cópia desse arquivo corresponde ao projeto original. Confirme o resultado do deploy na Vercel.

A publicação não remove o alerta do Google. Enquanto o aviso de segurança estiver ativo, suspenda o uso de credenciais e dados reais. Consulte o relatório Problemas de segurança no Search Console antes de retomar o uso.

## Publicar no GitHub Pages

1. Extraia o ZIP. Coloque o arquivo index.html na raiz da branch main de um repositório dedicado, por exemplo gestao-ferias. Inclua o arquivo de verificação se estiver atualizando o projeto original.
2. Em Settings → Pages, escolha Deploy from a branch, main, / (root) e Save.
3. Abra Visit site quando a publicação terminar. Copie o endereço HTTPS completo, inclusive a pasta do repositório e a barra final.
4. Em [URL Configuration](https://supabase.com/dashboard/project/nzruuecjnyaqgoddvwrv/auth/url-configuration), defina Site URL e adicione o endereço exato em Redirect URLs. Use esse endereço ao entrar e ao solicitar a recuperação de senha.
5. Mantenha a confirmação de e-mail ativa. O envio padrão do Supabase é limitado a endereços da equipe do projeto. Configure [SMTP próprio](https://supabase.com/docs/guides/auth/auth-smtp) para os demais endereços, inclusive para recuperar senhas. Não é necessário conceder acesso ao painel técnico do Supabase aos colaboradores.

## Primeiro acesso

1. No site publicado, clique em Criar conta. Use o e-mail do administrador indicado durante a configuração e uma senha exclusiva com pelo menos 8 caracteres. Confirme o e-mail e entre. A autorização já existe no banco e a senha é definida pelo titular.
2. Se o envio de e-mail ainda não estiver disponível, o proprietário do projeto pode criar sua própria conta em [Authentication → Users](https://supabase.com/dashboard/project/nzruuecjnyaqgoddvwrv/auth/users), em Add user → Create new user, com o endereço autorizado e confirmado pelo próprio titular. Não desative a confirmação de e-mail do projeto.
3. Em Gerenciar acessos, adicione cada e-mail autorizado. O colaborador cria a própria conta e confirma o endereço. A autorização não dispara um convite. Usuários autorizados podem ler, exportar, alterar e excluir registros da equipe. Apenas o administrador pode gerenciar acessos e importar uma cópia para o painel online vazio.
4. Para bloquear um usuário, selecione Revogar. A permissão de consulta e de gravação é removida no banco. Cópias já baixadas permanecem com o destinatário.
5. Ao recarregar a página, entre novamente. A sessão online fica na memória da aba.

## Operação

- Em Funcionários, cadastre nome, matrícula, base, função, vencimento e total do ciclo. Informe o vencimento de acordo com os registros do RH.
- Em Programação de férias, escolha o primeiro e o último dia. Ambos contam no saldo. A aplicação bloqueia sobreposições individuais e sinaliza coincidências entre colegas da mesma base. O aviso de vencimento não impede o lançamento.
- Clique no mês do gráfico para abrir o calendário, na base para filtrar funcionários e na situação para consultar o relatório. Os alertas consideram o saldo pendente vencido ou com até 90 dias para vencer.
- Em Relatórios, use Exportar Excel para gerar uma tabela com os filtros selecionados. CSV e Imprimir / PDF também estão disponíveis. Proteja os relatórios exportados, pois contêm dados pessoais.
- O modo online consulta alterações a cada 10 segundos na aba visível. Também é possível clicar em Sincronizar. Se houver conflito, anote a edição, cancele, sincronize e reaplique a mudança. Aguarde a confirmação de gravação.

## Migrar cadastros

Antes de substituir a versão anterior, abra nela o acesso local pelo mesmo navegador e perfil. Em Cópia de segurança, baixe um arquivo protegido por senha. Guarde a senha separadamente. Confira se a cópia não inclui exemplos fictícios. Entre no site online como administrador e selecione Cópia de segurança → Restaurar uma cópia. Só é possível importar no painel vazio com as bases originais. A cópia transporta registros, sem incluir contas ou permissões.

## Verificação após publicar

Confirme o acesso do administrador e de um usuário autorizado em navegadores diferentes. Use dados fictícios para testar a sincronização e a revogação antes de incluir informações reais. Se o e-mail não chegar, confira a pasta de spam, a configuração SMTP e os logs de autenticação.