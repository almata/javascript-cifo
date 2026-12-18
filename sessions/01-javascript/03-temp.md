## 🚦 Estructures de control condicionals

- Fins ara hem anat executant les instruccions de dalt a baix. Però què passa si volem mostrar un avís **només quan quedi una camisa**? Fem servir un `if` i posem entre claus les instruccions que depenen de la condició.

```js
const remaining = 1;
if (remaining === 1) {
  console.warn('Només queda una camisa! 😱');
}
console.log('Fi de la consulta');
```

- Canvieu el valor de `remaining` a `2`. Quina línia es continua mostrant? La **indentació** ens ajuda a veure d'un cop d'ull què hi ha dins del bloc. Les claus en marquen l'inici i el final.

### ↔️ I si la condició no es compleix?

- Amb `else` podem indicar què volem fer en cas contrari. Suposem, de moment, que la Laia sempre ens demanarà un nombre enter positiu de camises.

```js
let stock = 3;
const requested = 2;
if (requested <= stock) {
  stock -= requested;
  console.log('Comanda acceptada');
} else {
  console.log('No tenim prou estoc');
}
console.log('Unitats disponibles', stock);
```

- Proveu-ho amb `2`, `3` i `4`. Abans de cada prova torneu a començar amb tres camises. Ara feu de clients una mica més empipadors i demaneu-ne `-2`. **Acabem de fabricar dues camises!** Com pot ser? 🤨 Sembla que tenim un error al nostre codi... un _bug_! 🐞

### 🛑 Validem les dades amb `else if`

- Primer comprovarem si la quantitat és vàlida. Amb `Number.isInteger()` podem saber si el valor és un nombre enter. Si no ho és o si és inferior a 1, rebutjarem la petició. Només després té sentit mirar quantes camises tenim.

```js
const input = '2';
const requested = Number(input);
let stock = 3;
if (!Number.isInteger(requested) || requested < 1) {
  console.log('Quantitat no vàlida');
} else if (requested > stock) {
  console.log('No tenim prou estoc');
} else {
  stock -= requested;
  console.log('Comanda acceptada');
}
console.log('Unitats disponibles', stock);
```

- JavaScript comprova les condicions per ordre. Quan en troba una que es compleix, executa el bloc corresponent i se salta la resta de la cadena. Si no se'n compleix cap, executa l'`else` final.
- Proveu de demanar `'4.5'` camises. La quantitat supera l'estoc i també és incorrecta. Quin missatge surt? I si intercanviéssim l'ordre de les dues comprovacions amb els missatges corresponents?

---

## 🧪 Tests automàtics

- Canvieu únicament el valor d'`input` i torneu a executar el programa sencer. Tapeu les dues últimes columnes i anoteu els resultats que espereu. Després compareu-los amb la consola.

| `input`          | Missatge esperat    | Estoc final |
| ---------------- | ------------------- | ----------: |
| `'2'`            | Comanda acceptada   |           1 |
| `'3'`            | Comanda acceptada   |           0 |
| `'4'`            | No tenim prou estoc |           3 |
| `'0'`, `'-2'`    | Quantitat no vàlida |           3 |
| `'1.5'`, `'4.5'` | Quantitat no vàlida |           3 |
| `''`, `'dues'`   | Quantitat no vàlida |           3 |

- Canvieu expressament `requested > stock` per `requested >= stock`. Quin cas de la taula detecta l'error? Recupereu l'operador correcte abans de continuar. Recordeu el que hem comentat a l'inici de la sessió sobre la precisió i l'atenció al detall. El vostre programa ha de passar totes les proves, incloent tots els _edge cases_ que pugueu imaginar. Si no, els tests automàtics fallaran.

---
