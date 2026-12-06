# knradFund · notas del proyecto

App web (PWA) que muestra el neto de Jorge en el fondo de Polymarket que gestiona su hermano.
Se sirve con GitHub Pages desde la raíz de este repositorio. Versión actual: **v29** (6 dic 2026).

## Ficheros
- `index.html`: toda la app (HTML, CSS y JS en un fichero). La constante `VERSION` sale en el pie.
- `sw.js`: service worker. Solo cachea la propia app, nunca las consultas a Polymarket ni a la cadena. Subir `CACHE` en cada versión.
- `seed.json`: histórico base (`{"v":27, "hist":[{t,u}]}`). La app lo ignora si `v` < 27. Lleva una copia incrustada en `index.html` (`SEED_MINIMO`).
- `manifest.webmanifest`, `icon-k192.png`, `icon-k512.png`.

## Condiciones del fondo (MOU del 2 ago 2026)
- Entrada: 16 ago 2026. Pagó **21.129 USDC** con el fondo en **151,67 por unidad**, lo que da **139,3090 unidades**. Es su marca de agua.
- Unidades del fondo: **573,2446** a la entrada. Desde el **9 oct 2026 09:00 UTC** son **613,1496**: el gestor reinvirtió los 6.462,88 $ del side pocket del Nobel ("Yes — Other", MOU §6.2 y §6.6) a 161,96 por unidad, lo que le dio 39,9050 unidades nuevas. Side pocket actual: 0.
- Comisión de éxito: 20 % sobre lo que supere la marca de agua. Se cobra el 31 de diciembre.
- Comisión de gestión: 2 % anual, solo **a partir del 1 ene 2027** (antes no se muestra).

## Modelo de cálculo
- `u` = valor por unidad = NAV ÷ unidades en circulación.
- NAV = posiciones (Data API v2) + colateral (pUSD + USDC.e + USDC en Polygon) + perps − side pocket.
- Bruto = 139,3090 × u. Neto = bruto − comisión de gestión − 20 % × (lo que supere 21.129) − 21.129.
- La rentabilidad desde el 1 de enero se calcula frente al valor del 1 ene de la serie (104,81), no frente a 100.

## Fuentes de datos
- Posiciones: `https://data-api.polymarket.com/v2/positions?user=WALLET&status=OPEN|REDEEMABLE|MERGEABLE&filter_type=TOKENS&filter_amount=0`, con paginación por cursor. La v1 se retiró en octubre de 2026.
- Contraste: `/v2/value`. Actividad (conversiones y cobros): `/v2/activity`.
- Monedero: `0x4d0121458bb2f96c6440c0f3835d675ad3ce1645`.
- Colateral: `eth_call balanceOf` por RPC público (publicnode primero).
- Tipos de cambio: `api.frankfurter.dev/v2/rate/USD/EUR?providers=ECB` y `.../USD/PYG?providers=BCP`. Si fallan, `open.er-api.com/v6/latest/USD` (se marca como "mercado").
- Histórico del 1 ene al 24 nov 2026: saldo del monedero en betmoar, sin depósitos ni retiradas y sin los candidatos sucesores del Nobel. Es la serie de la v30 del gestor, con un punto diario. Después, lecturas del móvil.

## Protecciones
- No registra lecturas que lleguen por un proxy ni datos repetidos al céntimo (copia vieja).
- Si el NAV se desvía más de lo razonable (3 % + 2,5 % por día sin lectura, hasta un 25 %), pide confirmación.
- En España, Polymarket está bloqueado por los operadores: hace falta VPN. En las BVI funciona sin él (la eSIM sale por Texas y la API responde igual).

## Pantalla
- Abre en la pestaña "Mi entrada", en modo noche (hay botón de modo día) y en dólares, con botones US$, € y ₲ que convierten todos los importes al tipo de cambio de hoy.
- Muestra el neto total, el neto al mes (neto ÷ días × 30) y el rendimiento anual.

## Pendiente
- **31 dic 2026:** se cobra la comisión de éxito. Cambiar la marca de agua (`PAID`/`HWM_U`) según lo que se acuerde y ajustar las unidades si cambian.
- Preguntar al gestor por qué su serie da 104,81 el 1 de enero (+44,7 % hasta la entrada) cuando el precio de entrada se basó en +51,67 %.
- La migración de la v27 (`knrad:mig27`) convierte una sola vez las lecturas guardadas en el móvil después del 24 nov a la base de 613,1496 unidades. No tocar `SEED_FIN`.
