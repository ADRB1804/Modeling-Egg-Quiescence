# Modelado de la quiescencia de huevos de *Aedes aegypti*

Código que acompaña al artículo:

> **Modeling egg quiescence in Aedes aegypti population dynamics: effects of drought duration on viability and equilibrium stability**
> Alejandro D. Reckziegel, Diego H. Stalder, Christian E. Schaerer

Modelo poblacional por etapas (huevos, larvas, pupas y hembras adultas), no autónomo, que incorpora una
reducción exponencial de la viabilidad de los huevos según los días de sequía.

## Estructura

```
.
├── notebooks/
│   ├── Quiescence_model.ipynb        # Ajuste por mínimos cuadrados de la viabilidad exponencial (β) con IC 95 %
│   ├── Q0_parameters.ipynb           # Cómo cambia Q0 con la temperatura y la duración de la sequía (τ)
│   ├── Stability.ipynb               # Regiones de estabilidad de los equilibrios EP1 (Q0<1) y EP2 (Q0>1)
│   ├── Polynomial_expansion.ipynb    # Expansión simbólica de las condiciones de Routh-Hurwitz (sympy)
│   ├── Scenarios.ipynb               # Simulación de cuatro escenarios de lluvia y temperatura
│   └── Prueba_parametros_1mm.ipynb   # Simulación con datos reales (ASU 2021–2023), con y sin quiescencia
├── data/                             # Datos climáticos (ver data/README.md)
├── requirements.txt
└── README.md
```

## Instalación

Requiere Python 3.9 o superior.

```bash
git clone <URL-DEL-REPOSITORIO>
cd <NOMBRE-DEL-REPOSITORIO>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab notebooks/
```

Los notebooks usan rutas relativas, por lo que deben ejecutarse desde la carpeta `notebooks/`
(Jupyter lo hace por defecto al abrirlos).

## Datos

`Prueba_parametros_1mm.ipynb` necesita `ASU2021.csv`, `ASU2022.csv` y `ASU2023.csv` en `data/`.
Los demás notebooks no usan datos externos. Detalles del formato en [`data/README.md`](data/README.md).

## Licencia y cita

Pendiente de definir por los autores.
