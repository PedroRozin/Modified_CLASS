# CLASS modificado para obtener las deltas_primas
- Esta carpeta tiene el CLASS (https://github.com/lesgourg/class_public/tree/master/python) modificado para poder obtener las derivadas de las perturbaciones de materia en función de 'a' y para distintos k's (todo en gauge Newtoniano)
- Los cambios importantes están en 'perturbations.c' y 'output.c' y se pueden encontrar buscando la palabra 'acá' en el comando de busqueda ('ctrl.+F' o lo que sea)
- Todas las perturbaciones se guardan en un file llamado 'delta_prime_cdm.txt'. Se genera cuando se corre un .ini y se sobreescribe si se corre varias veces.
- test_delta_prime_gauge_newtonian.ini es el .ini que uso para generar perturbaciones. Modificar a gusto.
## Parámetro `write_delta_prime_file` (yes/no, default `yes`)
- Con `yes` (default) se escribe `delta_prime_cdm.txt` como siempre, así que los códigos anteriores siguen funcionando igual.
- Con `no` el archivo no se crea. Escribirlo es la mayor parte del costo de una corrida: el archivo se abre y se cierra en cada evaluación de las derivadas, para todos los k. Por ejemplo, con `mPk` y un solo k pedido, `compute()` baja de ~0.95 s a ~0.26 s.
- Las mismas cantidades llegan a Python sin el archivo, en los k pedidos con `k_output_values` y en los pasos aceptados del integrador:

```python
from classy import Class
M = Class()
M.set({'output': 'mPk', 'k_output_values': '0.0068,0.0816',   # en 1/Mpc
       'h': 0.68, 'Omega_m': 0.31, 'A_s': 2e-9, 'n_s': 0.965, 'gauge': 'newtonian',
       'write_delta_prime_file': 'no'})
M.compute()
p = M.get_perturbations()['scalar'][0]        # un diccionario por cada k pedido
p['a'], p['delta_cdm'], p['delta_prime_cdm'], p['delta_b'], p['delta_prime_b']   # derivadas respecto de tau
```

  Para pasar a derivadas respecto de a: `d/da = (d/dtau) / (a**2 * H)`, con `H = M.Hubble(1/a - 1)` en 1/Mpc.
- En un `.ini`: `write_delta_prime_file = no` (en una línea propia).

## Límites ampliados para pedir muchos k
- `_MAX_NUMBER_OF_K_FILES_` (`include/perturbations.h`): 30 → 128 valores en `k_output_values`.
- `_LINE_LENGTH_MAX_` y `_ARGUMENT_LENGTH_MAX_` (`include/parser.h`): 1024 → 8192 caracteres. Con el límite original, una lista larga de `k_output_values` se corta sin avisar.
