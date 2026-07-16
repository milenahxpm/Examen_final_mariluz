# Pregunta 1. Tamaño de muestra

## Enunciado

Dada una población con una desviación estándar de **8.6**, determinar el tamaño de muestra necesario para estimar la media poblacional con un error máximo de **±0.5** y un nivel de confianza del **99%**.

## Datos

- Desviación estándar (σ) = 8.6
- Error máximo permitido (E) = 0.5
- Nivel de confianza = 99%
- Valor Z = 2.576

## Fórmula

**n = (Z² × σ²) / E²**

## Desarrollo

n = (2.576² × 8.6²) / 0.5²

n = (6.6358 × 73.96) / 0.25

n = 490.76 / 0.25

n = 1963.04

Se redondea al entero superior:

**n = 1964 participantes**

## Código en RStudio

```r
sigma <- 8.6
E <- 0.5
Z <- qnorm(0.995)

n <- (Z^2 * sigma^2) / E^2
ceiling(n)
```

## Resultado

Se requiere una muestra mínima de **1964 participantes** para estimar la media poblacional con un nivel de confianza del **99%** y un error máximo permitido de **±0.5**.
