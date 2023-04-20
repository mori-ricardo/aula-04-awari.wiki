# Instalação nochalks

Ultima instalação realizada (modelo)

cursos.fazzoph.com.br
dominio: cursos.fazzoph.com.br
hash: aQWRyFN5MWAe9mHJPRnQIaN91S12Kl2BCqlurINv6L1JzdR3T6
email: contato@fazzoph.com.br

usuario: fazzoph592
senha: enyAztvzivcAPv7VgK

dominio_nc: fazzoph592.nochalks.com
usuario_banco: fazzoph592_nc3 

user admin cliente
contato@fazzoph.com.br
senha usuario nochalks: 9trfmPtqw4zjHx4CHP

usuario admin jmv
jmv@jmv.com
WLzHyWP7hU7LKVCwhq
==============================================

instalação nochalks, alterar dominio nome de usuario senha e email para os do cliente e rodar o comando:

/usr/local/cpanel/scripts/wwwacct cursos.fazzoph.com.br fazzoph592 enyAztvzivcAPv7VgK 0 paper_lantern n y n 2 unlimited 100 50 100 0 y root PHP_EMPRESARIAL 50 50 default contato@fazzoph.com.br 0 en y unlimited

Agora para criar e dar permissões do banco de dados trocar usuario_ e senha, para os do cliente criados acima.  

`uapi --user=fazzoph592 Mysql create_database name=fazzoph592_nc3`
`uapi --user=fazzoph592 Mysql create_user name=fazzoph592_nc3 password=enyAztvzivcAPv7VgK`
`uapi --user=fazzoph592 Mysql set_privileges_on_database user=fazzoph592_nc3 database=fazzoph592_nc3 privileges=ALL`

gerar key onde tem uqe ser alterado o nome do usuario pelo novo

`su fazzoph592`
`ssh-keygen -t rsa -f ~/.ssh/id_rsa -q -N ""`
`cat   ~/.ssh/id_rsa.pub`
`exit`

copiar o nome e a key e colar no comando abaixo e rodar o comando

curl --fail --request POST --header "PRIVATE-TOKEN:glpat-v_LBj9NX92saP4o_ayKT"  --header "Content-Type: application/json" --data '{"title": "fazzoph592@nc10.nochalks.com", "key": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDUa66uPE8ObSDVJNV6rlcgB+To1ulaYW/OKO0fVMstcGw+/eTsQq82mHpwSMQcGv4nFoc917B+M25MsJOkAaITEP6630aFl5ANZKUFqIjXaO2ylvWujgdJMJ56JC2yNWFzxxyPfEWMjJYTbMOiryYBF3UL40kbbEw91msfWw/aovYM9bZuSHKFNcYxUkBuXfANcTyPwU7YILnosnFbEqYAy35f41GeUz/dyFIMyq/La47UE8XKlKM/8ZvbzWYdn7wWQkjcywjZz39m7nwa9NQGJIIKIyjWjMOhNVyO+bgG/uvhkMfsB/YgWK//46HxUPMtIgREb7KR6qd1yBdnh2W7 fazzoph592@nc10.nochalks.com", "can_push": "no"}' "https://gitlab.jmvtechnology.com/api/v4/projects/19/deploy_keys/"

agora criar o repositorio, vincular ao cpanel e clonar o mesmo. 

/usr/bin/uapi --user=fazzoph592 VersionControl create type=git name=nochalks3 repository_root=/home/fazzoph592/repositories/nochalks3 source_repository='{"remote_name":"origin","url":"ssh://git@gitlab.jmvtechnology.com:145/nochalks/v3/nochalks3.git"}'

/usr/bin/uapi --user=fazzoph592 VersionControl update type=git name=nochalks3 repository_root=/home/fazzoph592/repositories/nochalks3 branch=master

su fazzoph592
cd ~
mv public_html public_html_backup
ln -s ~/repositories/nochalks3/public ~/public_html
chmod 755 repositories
chmod 755 repositories/nochalks3
cd ~/public_html ; unlink public
cp ~/repositories/nochalks3/.env-production-sample ~/.env_backup`

#Antes de editar é necessário pegar os dados de porta LARAVELS e ECHO no arquivo /etc/nginx/custom_rules

#Conferir portas que não estejam em uso ainda

#Edição arquivo /etc/nginx/custom_rules usuario root

#Copiar as chaves laravels e laravel echo de acordo com o padrão no arquivo e salvar

if ($host ~ "fazzoph592.nochalks.com|cursos.fazzoph.com.br") {
    set $PORT_SOCKET_IO 6104;
}

if ($host ~ "fazzoph592.nochalks.com|cursos.fazzoph.com.br") {
    set $PORT_LARAVELS 5204;
}

#Verificar as configuração e reiniciar o serviço
nginx -t
systemctl restart nginx

#Mensagens de sucesso:
#nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
#nginx: configuration file /etc/nginx/nginx.conf test is successful

#Com usuario do cliente:

vi ~/.env_backup
#Edição do arquivo
#APP_NAME="fazzoph592"
#APP_HOST="fazzoph592"
#APP_URL="https://fazzoph592.nochalks.com"
#DB_DATABASE=fazzoph592_nc3
#DB_USERNAME=fazzoph592_nc3
#DB_PASSWORD=enyAztvzivcAPv7VgK
#REDIS_DB=155
#REDIS_CACHE_DB=155
#LARAVELS_LISTEN_PORT=5226
#LARAVEL_ECHO_SERVER_PORT=6026

#Executar o script:
cd ~/repositories/nochalks3/deploy/cpanel/
./master-install.sh

#Permissão dos scripts:
chmod +x ~/repositories/nochalks3/deploy/cpanel/start.sh
chmod +x ~/repositories/nochalks3/deploy/cpanel/check-update.sh

cd ~/public_html
unlink public
cp ~/repositories/nochalks3/public/.htaccess_sample ~/repositories/nochalks3/public/.htaccess

#Edição do crontab:

* * * * * lsphp ~/repositories/nochalks3/artisan schedule:run >> /dev/null 2>&1
25 03 * * * ~/repositories/nochalks3/deploy/cpanel/check-update.sh

exit

curl --request POST \
  --url https://middleware.nochalks.com/api/platforms \
  --header 'authorization: 639dd5a0a149ddbd1be06e682808d16d65377c7b' \
  --header 'content-type: application/json' \
  --data '{
    "domain": "fazzoph592.nochalks.com"
}'

curl --request POST \
  --url https://middleware.nochalks.com/api/platforms-settings/ \
  --header 'authorization: 639dd5a0a149ddbd1be06e682808d16d65377c7b' \
  --header 'content-type: application/json' \
  --data '{"screencast":{"color": "#F00", "time":2000, "fontSize":"9px", "status":true, "opacity":24}, "hash":"1dU1VPAI1clSGf4mV6ePOgjNbtEvCGqoS33J2bd3QIrA5v1VgN", "cursos.fazzoph.com.br": "fazzoph592.nochalks.com"} '

Trecho do vídeo Cloudflare: 26:51
Apenas redirecionamento da plataforma nochalks

Copiar DNs do dominio do cliente
chin.ns.cloudflare.com
dan.ns.cloudflare.com

Criar o domínio nochalks.com conforme imagem abaixo em Cpanel > Dominios

![https://i.imgur.com/WRTCIoY.png](https://i.imgur.com/WRTCIoY.png)

Na plataforma do cliente, logar com usuario god.

Modo Deus preencher os dados:
hash, quantidade de usuarios, qtde de planos: 10000, email(não muda)
Salvar duas vezes

Aba SMTP:

Criar email para o cliente (caso seja dominio administrado pela jmv, adicionado mais acima) contato@dominiodocliente

Preehcner dados de email do cliente:
host: nc10.nochalks.com
porta: 465
usuario: contato@cursos.fazzoph.com.br
senha: #sdfg@sfhgjJgd23jmv125@N0c10Str3amJMV##@!

Criar ususarios:

admin
email do cliente / senha gerada

jmv
jmv@jmv.com / senha gerada