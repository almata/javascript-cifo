# 🌿 Sessió 02

# Git, GitHub i tipus de variables

> 📚 Mòdul 1 – Algorísmica bàsica i sintaxi del llenguatge JavaScript  
> 🗓️ 17 de desembre de 2026  
> 🫟 _La sessió on fem desaparèixer un fitxer sense esborrar-lo_

---

## 🔍 Programació professional

- Imagineu que us demano que em lliureu un fitxer anomenat `activitat-1.js` i me n'envieu un que es diu `Activitat_1.js`. «Home, Albert, ja es veu que és el mateix!» Efectivament, si faig correcció manual, sí que ho veig. Però una eina de correcció automàtica buscaria `activitat-1.js` i no el trobaria.
- Programar professionalment exigeix **precisió i atenció al detall**. Acostumeu-vos a repassar les instruccions de lliurament de cada activitat. Com s'han de dir els fitxers? En quina carpeta han d'estar? Què heu de pujar a l'aula?
- Sovint les empreses corregeixen les proves tècniques amb **tests automàtics**. Si us demanen que el programa retorni el nombre `25` i vosaltres mostreu per consola el text `'25 €'`, la prova pot fallar encara que hàgiu calculat perfectament el preu.
- Avui en dia hi ha **molta competència**. Poseu les coses fàcils a qui revisi la vostra candidatura.
- El **portafolis** és clau per aconseguir feina. Trieu alguns projectes personals que pugueu ensenyar. **Pocs i de qualitat**. Expliqueu a cada `README.md` quin problema resol aquell projecte i afegiu-hi una captura i un enllaç a la demo.
- Faciliteu la vida als recruiters. Si la vostra aplicació necessita un usuari, creeu-ne un de prova i indiqueu-ne les credencials. Si calen instruccions, assegureu-vos que siguin poques i clares. Si calen **massa** instrucciones, potser el projecte no és prou intuïtiu i caldria millorar-lo.

---

## 🏋️ Motivació vs disciplina

- En la línia del que vam comentar en la sessió anterior i ara que s'apropa un nou any, quants de vosaltres heu començat algun cop el gener amb la ferma intenció d'anar al gimnàs tres dies a la setmana? I quants hi continuàveu anant al març? 🙋
- La **motivació** és genial per apuntar-se a un curs, preparar l'entorn i escriure les primeres línies de codi. El problema és que acostuma a durar poc. El dia que porteu dues hores mirant un error que no enteneu, la motivació comença a abandonar-vos...
- Recordeu allò del [Marcos Vázquez](https://www.fitnessrevolucionario.com): **Avui no tens ganes d'entrenar? Cap problema, entrena sense ganes.** 😉
- Com es tradueix això a la programació? Si havíeu reservat una estona per practicar i avui us fa mandra, obriu igualment el projecte. Proveu de reproduir l'error d'ahir, canvieu una sola cosa i comproveu què passa. Ja esteu entrenant.
- La **disciplina** també consisteix a prendre decisions abans que arribi la mandra. «Aquest Nadal practicaré JavaScript» queda molt bé. Quins dies? A quina hora? Quantes hores seran en total durant tot el període nadalenc?
- Recordeu que sou i sereu sempre els **màxims responsables del vostre aprenentatge**. Un curs pot ajudar. Un professor pot orientar. Però els únics que realment esteu compromesos amb el vostre progrés sou vosaltres mateixos. 💪

---

## 🐙 Eines – GitHub _[recordatori sessió 01]_

- [Git](https://git-scm.com) és un sistema de control de versions que ens permet mantenir un historial dels canvis que fem al codi. Amb Git podem tornar enrere si alguna cosa falla i també podem treballar en paral·lel amb altres persones sense que els canvis d'uns interfereixin amb els dels altres.
- Prepareu Git al vostre ordinador i creeu-vos un compte a [GitHub](https://github.com) tan aviat com pugueu. Git us permetrà mantenir un historial dels canvis al vostre ordinador i GitHub us servirà per allotjar els repositoris en línia.
- Familiaritzeu-vos amb les **ordres de Git** més habituals. Per exemple:
  - `git status` per veure quins fitxers han canviat,
  - `git add` per preparar els canvis que voleu desar,
  - `git commit` per incorporar els canvis a l'historial.
- Treballeu les activitats del curs sempre en **repositoris privats**. Així podreu tenir el codi a GitHub i decidir qui té accés a les vostres solucions. 🔒
- Feu **commits petits** i escriviu un missatge que expliqui què heu canviat. D'aquí a un mes, «Valida el correu del formulari» us donarà moltes més pistes que «Canvis». 🧱
- Les empreses que us entrevistin poden consultar el vostre **perfil de GitHub**. Aneu-lo cuidant des d'ara i aprofiteu els projectes personals que pugueu fer públics per mostrar com treballeu.
- Si fins ara no heu tocat mai Git, no patiu. En la propera sessió veurem com treballar amb aquesta eina.

---

## 🌿 Demo – Git i GitHub

- Farem una demo treballant amb dos fitxers de text molt senzills. Res de JavaScript de moment.
- Farem servir Git per gestionar les versions del projecte al nostre ordinador i GitHub per tenir-ne una còpia remota.
- Són dos eines independents, per bé que molt relacionades. Al mercat professional, Git és un estàndard absolut, gairebé sense competència. GitHub és també la plataforma més popular per allotjar repositoris, però en aquest cas sí que hi ha altres alternatives que també tenen força acceptació.

### 🔧 Preparem el terreny

- Obriu el terminal de VS Code en una carpeta que **no formi part de cap repositori**.
- Executeu les comandes següents, sempre d'una en una:

```bash
git --version
mkdir DemoGit
cd DemoGit
git status
```

- Ens retornarà un primer error. Normal. Hem creat una carpeta i hi hem entrat, però encara no li hem dit a Git que volem controlar les versions del que hi posem.

```bash
git init
git status
ls -la
```

### 🗂️ Què és exactament un repositori?

- Compareu els dos `git status`. Ara Git ens diu a quina **branca** som i ens informa que encara no hem fet cap **commit**. Un commit és una versió del projecte que decidim desar a l'historial.
- Obriu la carpeta `DemoGit` amb l'explorador de fitxers. Sembla buida, oi? En canvi, amb `ls -la` veiem també els fitxers i directoris ocults. Busqueu-hi el directori `.git`. Això és el que ha creat `git init`.
- Dins de `.git`, Git guarda l'historial de commits, la configuració del repositori, les referències a les branques i als repositoris remots i l'índex que farem servir d'aquí a un moment.

> 🚨 Si esborrem el directori `.git` continuem tenint els arxius al directori, però perdem l'historial de canvis que controla Git (el repositori). Tornar a executar `git init` crea un nou repositori buit.

### 📄 El primer fitxer i el primer commit

- Obriu la carpeta `DemoGit` amb VS Code. Creeu-hi el fitxer `file-1.txt`, escriviu-hi «Aquest és el meu primer fitxer» i guardeu-lo. Si preferiu treballar des de la línia de comandes, podeu jugar amb eines com `touch` o `nano`. Després de guardar l'arxiu, executeu les ordres següents:

```bash
git status
git add file-1.txt
git status
```

- El primer cop, `file-1.txt` apareix a _Untracked files_. Git veu que hi ha un fitxer nou i encara no en fa el seguiment. Després de `git add` apareix a _Changes to be committed_. Què hem fet exactament?

| On som?                | Què hi tenim?                                  | Com hi arriba?           |
| ---------------------- | ---------------------------------------------- | ------------------------ |
| Directori de treball   | El fitxer tal com el tenim ara al disc         | El desem des de l'editor |
| Índex o _staging area_ | El contingut que preparem per al proper commit | `git add file-1.txt`     |
| Historial local        | Les versions que ja hem desat a Git            | `git commit`             |

- Si és la primera vegada que feu servir Git, haureu de configurar quin nom i quin correu voleu que apareguin als commits.

```bash
git config user.name "Albert Mata"
git config user.email "hello@albertmata.com"
```

- Ara sí, desem la primera versió i consultem l'historial tant en format llarg com curt.

```bash
git commit -m "Crea el primer fitxer de text"
git log
git log --oneline
```

- Localitzeu l'autor, la data, el missatge i l'identificador del commit. Quina part de l'identificador reconeixeu a la versió resumida?
- Escriviu els missatges en imperatiu. «Corregeix el càlcul de l'IVA» ens diu què hem fet. «Canvis», «Més canvis» i «Ara sí que sí» ens obligaran a obrir els tres commits per esbrinar en quin vam arreglar el problema. En anglès s'acostuma a proposar que el text del commit hauria de poder continuar la frase «If applied, this commit will...». Per exemple: «If applied, this commit will create the first text file».

### 🔬 Podem tenir el mateix fitxer preparat i pendent de preparar?

- Afegiu una segona línia a `file-1.txt` amb el text «Avui aprenem Git» i deseu-lo. Com que Git ja en fa el seguiment, ara us dirà que el fitxer està modificat.

```bash
git status
git diff
git add file-1.txt
git diff
git diff --staged
```

- Per què el segon `git diff` no mostra res? Perquè compara el directori de treball amb l'índex i ara mateix coincideixen. Amb `git diff --staged` comparem l'índex amb el darrer commit. Aquí sí que veiem la segona línia.
- Afegiu-hi una tercera línia, «I després provarem GitHub», i deseu el fitxer. **Aquesta vegada no feu encara el `git add`**. Quantes línies tindria el fitxer si féssim ara un commit? 🤔

```bash
git status
git diff
git diff --staged
```

- El mateix fitxer apareix dues vegades! La segona línia està preparada i la tercera encara no. Si ara féssim el commit, la versió guardada tindria **dues línies**. Volem que en tingui tres, de manera que tornem a preparar el fitxer.

```bash
git add file-1.txt
git diff --staged
git commit -m "Afegeix els dos temes de la demo"
git log --oneline
git status
```

- Tenim dos commits. Quants en podeu veure a GitHub? **De moment, cap ni un.** Fins aquí podríem haver fet tota la pràctica sense connexió a internet. 📵

### ☁️ Vinculem el repositori local amb GitHub

1. Entreu a [GitHub](https://github.com/new) amb el vostre compte i creeu un repositori. L'anomenarem `DemoGit` per comoditat, tot i que el nom podria ser diferent del de la carpeta local.
2. Deixeu-lo **buit**. Si hi afegiu un `README.md`, una llicència o un `.gitignore` des de GitHub, ja tindreu un primer commit independent dels dos que acabem de fer. Mala idea.
3. Copieu l'adreça HTTPS que us mostra GitHub i feu-la servir en lloc de la de l'exemple.

```bash
git remote add origin https://github.com/almata/DemoGit.git
git remote -v
git branch -M main
git push -u origin main
```

- `origin` és el nom curt que hem donat al repositori remot. Amb `git remote -v` comprovem que tant per rebre canvis com per enviar-ne fem servir l'adreça correcta.
- Amb `git branch -M main` ens assegurem que la branca actual es digui `main`.
- Amb `git push` enviem els commits a GitHub. Si us demana que inicieu sessió, seguiu les indicacions del gestor de credencials. L'opció `-u` vincula la branca local `main` amb `origin/main`. A partir d'ara, en aquesta branca, ens estalviarem escriure `origin main` cada vegada.
- Refresqueu la pàgina de GitHub. Obriu `file-1.txt` i comproveu que hi ha les tres línies. Entreu a l'historial i compareu els identificadors dels dos commits amb els de `git log --oneline`.

### 🌵 Treballem en una branca nova

- Imagineu que la versió de `main` funciona i volem provar una funcionalitat que no sabem si acabarem incorporant. Una **branca** ens permet continuar fent commits a partir d'aquest punt sense moure `main`. Per a la demo, la gran novetat serà afegir un segon fitxer. 😎

```bash
git branch
git switch -c newfeature
git branch
```

- L'asterisc indica la branca activa. La primera vegada era al costat de `main`. L'opció `-c` crea la branca `newfeature` i `switch` ens hi situa. De moment totes dues branques apunten al mateix commit.
- Creeu `file-2.txt` amb el text «Aquest és el meu segon fitxer» i deseu-lo. Abans de fer el commit, comproveu on és l'asterisc!

```bash
git status
git add file-2.txt
git status
git commit -m "Crea el segon fitxer de text"
git push -u origin newfeature
```

- Torneu a GitHub. Si esteu mirant `main`, només veureu el primer fitxer. Desplegueu el selector de branques i trieu `newfeature`. Quants fitxers hi ha ara? I quants commits té cada branca?

### 🌳 El fitxer que desapareix i la fusió de branques

- Deixeu l'explorador de fitxers obert al costat del terminal. Abans d'executar cada `git switch`, intenteu endevinar què passarà amb `file-2.txt`. 🪄

```bash
git switch main
ls -la
git switch newfeature
ls -la
git switch main
git log --oneline --graph --all --decorate
```

- On ha anat a parar el segon fitxer? Git adapta el contingut de la carpeta a la versió que correspon a la branca que heu triat. A `main` encara som al segon commit. El fitxer es va crear al tercer, a `newfeature`.
- Això vol dir que fins i tot podríem fer servir Git per tenir arxius a la nostra màquina però realment amagats. Quan els volem mostrar, només cal canviar de branca. Evidentment Git no està pensat per fer això, però és un _side effect_ (efecte col·lateral) que pot ser útil en alguns casos. 😏
- Ara imaginem que ens agrada com ha quedat la nova funcionalitat i la volem incorporar a `main`. Hem de fusionar branques. Però la direcció de la fusió és important. Ens hem de situar a la branca que ha de rebre els canvis i des d'allà indiquem quina branca hi volem incorporar.

```bash
git branch
git merge newfeature
git log --oneline --graph --all --decorate
ls -la
git status
```

- Si `git status` us diu que aneu un commit per davant d'`origin/main`, vol dir que la fusió ja està feta al vostre ordinador. A GitHub, en canvi, `main` encara apunta al segon commit. Com ho arreglem?

```bash
git push
```

- Torneu a GitHub, seleccioneu expressament `main` i comproveu que ara hi ha tots dos fitxers. Si us heu quedat a `newfeature`, fa estona que els veieu! 😉

### 🧹 Fem neteja

- Ja hem incorporat els canvis a `main` i els hem enviat a GitHub. Podem eliminar la branca de la funcionalitat.

```bash
git branch
git branch -d newfeature
git branch
git log --oneline
```

- Continuem tenint els dos fitxers i els tres commits. Hem eliminat el nom local `newfeature` i podem arribar a tots tres commits des de `main`. Si ja no necessitem la branca remota, també la podem eliminar a GitHub des del terminal.

```bash
git push origin --delete newfeature
git branch -a
```

### ✅ Què farem a partir d'ara?

- Sempre que reprenem un projecte, comprovem amb `git status` en quina branca som i si tenim canvis pendents. Si hem treballat des d'un altre ordinador, amb la carpeta de treball neta fem `git pull` per incorporar els canvis prèviament enviats al repositori remot.
- Creem sempre una branca per a cada funcionalitat, fem **commits petits** i revisem amb `git diff --staged` què estem a punt de guardar. Recordeu que els commits locals es queden al vostre ordinador fins que feu `git push`.
- Fem servir un fitxer `.gitignore` per indicar quins fitxers volem que Git ignori. Per exemple, el directori `node_modules/` i els fitxers `.env` amb claus privades. Hem d'afegir aquestes regles abans de preparar els fitxers. Git continuarà fent el seguiment dels que ja tingui registrats encara que afegim a `.gitignore`.
- Si preferiu treballar amb una interfície gràfica, proveu el control de versions de **VS Code** o [GitHub Desktop](https://desktop.github.com).

---

## 🧩 Tipus de dades

- Tornem a la botiga de la primera sessió. 👕 Una camisa costava 25 € i ens en quedaven tres. Quan la Laia escriu un 2 al formulari, com podem saber si el programa rep el nombre `2` o el text `'2'`? I per què ens hauria de preocupar?

```js
console.log(2 + 1); // 3
console.log('2' + 1); // '21'
console.log(typeof 2); // 'number'
console.log(typeof '2'); // 'string'
console.log(typeof (2 <= 3)); // 'boolean'
```

- L'operador `typeof` ens diu de quin tipus és un valor. Al darrer exemple, primer es resol la comparació que hi ha entre parèntesis.

### 🧮 Quins tipus ens trobarem més sovint?

| Tipus       | Exemple             | Què representa a la botiga?                                                              |
| ----------- | ------------------- | ---------------------------------------------------------------------------------------- |
| `string`    | `'Laia'`, `'08001'` | Un nom o un codi postal o un telèfon (encara que els formin només dígits!)               |
| `number`    | `3`, `24.95`        | Les unitats en estoc o el preu d'una camisa                                              |
| `boolean`   | `true`, `false`     | Si tenim prou unitats per servir la comanda                                              |
| `undefined` | `undefined`         | El valor d'una variable declarada amb `let` a la qual encara no hem assignat res         |
| `null`      | `null`              | L'absència d'un valor que indiquem expressament, com ara un cupó que encara no hem triat |

- Fixeu-vos que per escriure decimals en JavaScript fem servir el **punt**. De manera lliure, podem fer servir també el caràcter `_` per separar milers, com a `1_000_000`. Això no afecta el valor numèric, només facilita la lectura.
- Més endavant veurem com agrupar les dades d'una camisa en un **objecte** i com guardar una llista de productes en un **array**.

### 🔄 Convertim el text del formulari

- Quan llegim la propietat `value` d'un camp de text d'un formulari, obtenim un `string`. Si hi volem sumar una unitat, ens convé convertir-lo abans amb `Number()`.

```js
console.log(Number('2') + 1);
console.log(String(25) + ' €');
console.log(Number('dos'));
console.log(Number('two'));
console.log(Number(''));
```

- `NaN` vol dir _Not a Number_. Ens indica que la conversió no ha donat un nombre vàlid.

---

## 📦 Variables i constants

- A la primera sessió vam fer servir `const` i `let` i vam dir que mai ens interessarà fer servir `var`.

```js
const unitPrice = 25;
let quantity = 1;
const initialTotal = unitPrice * quantity;
quantity = quantity + 1;
console.log(quantity); // 2
console.log(initialTotal); // 25
console.log(unitPrice * quantity); // 50
```

- **Declarar** una variable és donar-li un nom. Si a la mateixa línia li donem un primer valor, també l'estem **inicialitzant**. A `let quantity = 1;` fem totes dues coses.
- Llegiu `quantity = quantity + 1;` començant per la dreta. Agafem el valor actual de `quantity`, hi sumem una unitat i assignem el resultat a `quantity`. El signe `=` és una **assignació**. Si ho llegiu com una equació de matemàtiques, no us quadrarà. 😅
- Amb `let` podem tornar a assignar un valor a la variable. Amb `const` li hem de donar un valor inicial i no li'n podem assignar cap altre.
- Per què `initialTotal` continua valent 25? Quan JavaScript ha executat aquella línia ha desat el resultat de la multiplicació. Si després canviem la quantitat, cal tornar a fer el càlcul. **Què passaria si declaréssim `initialTotal` amb `let`?** Feu la prova canviant únicament aquesta paraula.

### 🏷️ Com triem els noms?

- Compareu `const x = a * b;` amb `const totalPrice = unitPrice * quantity;`. Quina de les dues línies us agradaria trobar si us toqués corregir un error en un programa de 2.000 línies?
- Farem servir noms descriptius en anglès i la convenció **camelCase**. Comencem amb minúscula i posem en majúscula la inicial de cada paraula següent, com a `availableStock` o `hasDiscount`. Compte, que `unitPrice` i `unitprice` són dos noms diferents!
- Comenceu amb `const` i feu servir `let` quan preveieu que haureu de reassignar el valor. En codi antic també trobareu `var`. Té unes regles d'abast diferents que ens podem estalviar de moment.

---

## 🧮 Sentències i operadors

- A `const total = 25 * 2;`, el fragment `25 * 2` és una **expressió** que produeix el valor `50`. La línia sencera és una declaració. A la línia següent podríem escriure la **sentència** `console.log(total);` per mostrar el resultat.
- Els **operadors** ens permeten combinar valors. A `25 * 2`, l'operador és `*` i els dos operands són `25` i `2`. Anem a veure quins ens poden ser útils a la botiga.

### 🛒 Fem números

```js
const price = 25;
const units = 3;
const shipping = 5;
console.log(price * units + shipping); // 80
console.log(price * (units + shipping)); // 200
console.log(price - 5); // 20
console.log(price / 2); // 12.5
console.log(7 % 3); // 1
```

- Les dues primeres operacions tenen els mateixos nombres i els mateixos operadors. On és la diferència? La multiplicació té prioritat sobre la suma. Amb els parèntesis podem alterar aquest ordre. En quin dels dos casos estem cobrant correctament les despeses d'enviament? 📦
- El símbol `%` calcula el **residu de la divisió**. Si empaquetem set camises en capses de tres, ens en sobra una. Per tant, res a veure amb percentatges. Si el que volem és calcular un descompte del 20 % sobre el preu d'una camisa, escriurem `price * 20 / 100`.
- Recordeu l'increment de la cistella? Podem abreujar `quantity = quantity + 1;` escrivint `quantity += 1;`. Per treure'n dues, faríem `quantity -= 2;`. També podem posar `quantity++` i `quantity--` per sumar o restar una unitat. Fins i tot podem posar els `++` davant de la variable, com a `++quantity`, tot i que el codi no és totalment equivalent.

### ⚖️ Comparem valors

```js
console.log(3 < 3); // false
console.log(3 <= 3); // true
console.log(3 > 0); // true
console.log(3 >= 1); // true
console.log('3' == 3); // true
console.log('3' === 3); // false
console.log('3' !== 3); // true
```

- Si ens queden tres camises i ens en demanen tres, les podem vendre? És aquí on el signe `=` afegit a `<=` pot determinar si acabem fent la venda o la perdem.
- Amb doble igual `==`, JavaScript pot convertir els valors abans de comparar-los. Durant el curs farem servir sempre triple igual `===` i `!==` per comprovar la igualtat i la desigualtat estrictes. Si els tipus són diferents, ja sabem que els valors no són estrictament iguals.

### 🧠 Combinem condicions

- Oferim enviament gratuït a qui gasti 50 € o més o bé tingui un cupó. A més, per poder servir la comanda, cal que la quantitat sigui positiva i també que tinguem prou estoc (totes dues coses a la vegada). Com escriuríeu aquestes dues regles?

```js
const total = 25;
const hasCoupon = true;
const requested = 1;
const stock = 3;
const freeShipping = total >= 50 || hasCoupon;
const canSell = requested > 0 && requested <= stock;
console.log(freeShipping); // true
console.log(canSell); // true
console.log(!canSell); // false
```

- Quan combinem booleans, amb `&&` (en altres llenguatges del pleistocè `AND`) cal que es compleixin totes dues condicions. Amb `||` (aka `OR`) n'hi ha prou que se'n compleixi una. I amb `!` invertim el valor. Proveu ara de treure el cupó i canviar el total a 50 €. Continuem oferint enviament gratuït?

---

[← Sessió 01](01-primers-passos.md) – [Índex de sessions](../../README.md)
