# Componente1

## cursos  de angular

### curso de compodoc
>- https://www.udemy.com/course/compodoc-crea-documentacion-en-angular-ionic/learn/lecture/13589698?components=add_to_cart%2Cbase_purchase_section%2Cbuy_button%2Ccacheable_buy_button%2Cdeal_badge%2Cdiscount_expiration%2Cgift_this_course%2Clifetime_access_context%2Cprice_text%2Cpurchase%2Cpurchase_tabs_context%2Crecommendation%2Credeem_coupon%2Cone_click_checkout#overview

### datos


###
>- ng new mf-host --no-standalone
>- npm install -D @angular-architects/module-federation
>- ng add @angular-architects/module-federation --project mf-remote --port 4200 --type host

>- ng add @angular-architects/module-federation --project mf-shell --port 4200 --type host
>- ng add @angular-architects/module-federation --project mf-shopping --port 4201 --type remote
>- ng add @angular-architects/module-federation --project mf-payment --port 4202 --type remote

>- ng new mf-shell --style=scss --routing=true
>- ng new mf-payment --style=scss
>- ng new mf-shopping --style=scss --routing=true
>- ng g c components/login -m login.module
>- --port 4200 --type host

### comandos aws s3 despliegue en bucket independiente
>- Cuenta IAM agregarle
>- agregar politica directamente AmazonS3ReadOnlyAccess IAM 
>- agregar politica directamente AmazonS3FullAccess IAM 
>- aws s3 ls --profile myprofile 
>- aws sts get-caller-identity 
>- aws s3 sync dist/ s3://mf-remoto --acl public-read 
>- aws s3 sync dist/mf-remoto s3://mf-remoto 
>- aws s3 ls s3://mf-remoto 
>- aws s3 ls s3://tu-bucket --recursive | grep index.html 
>- aws s3 cp dist/mf-remoto/index.html s3://mf-remoto/index.html 
>- aws s3 sync dist/mf-remoto/ s3://mf-remoto
Configurar cors en permisos 
[ 
  { 
    "AllowedHeaders": ["*"], 
    "AllowedMethods": ["GET"], 
    "AllowedOrigins": ["*"], 
    "ExposeHeaders": [] 
  } 
] 
>- npm run build
>- aws s3 sync dist/mf-host/ s3://mf-host 

### comandos aws s3 despliegue en bucket compartido
>- aws s3 sync dist/mf-host s3://mf-host-and-remote/

### actualizar versión de angular
>- ng update @angular/cli@19 @angular/core@19
>- ng update @angular/cli@20 @angular/core@20

### habilitar el coverage
https://www.tutorialspoint.com/angular_cli/angular_cli_code_coverage.htm

### angular persistente
>- npm install @ngrx/store @ngrx/store-devtools

### realizar publicación en apache tomcat o rethad 7.2 EAP
1 con powershell node .\node_modules\@angular\cli\bin\ng build --base-href="/angularroure/" --output-path="tomcat_publish/salida" 
2 abrir la carpeta salida ruta frontend/tomcat_publish/
3 copiar la carpeta WEB-INF dentro de salida ruta frontend/tomcat_publish/salida/
4 dentro de frontend/tomcat_publish/salida gitbash(unix, linux) si usas java 7 'C:\Program Files\Java\jdk1.7.0_80\bin\jar.exe' cvf angularroute.war *
5 copiar angularroute.war y pegar en otra ruta para que no se borre, se encuentra en frontend/tomcat_publish/salida/