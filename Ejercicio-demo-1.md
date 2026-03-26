Bienvenidos a el Demo1 wiki!

Este proyecto calcula el valor de π mediante integración numérica (método del rectángulo) aprovechando el paralelismo a nivel de hilos con OpenMP. La integral utilizada es:
π=∫0141+x2 dx\pi = \int_0^1 \frac{4}{1+x^2} \, dxπ=∫01​1+x24​dx
Se divide el trabajo entre múltiples hilos, donde cada hilo procesa un subconjunto de los pasos de integración y acumula su resultado parcial en un arreglo privado (sum[id]), evitando condiciones de carrera.

**Codigo Fuente**
```
#include <stdio.h>
#include <omp.h>
static long num_pasos = 1.9e9;
double paso;
#define NUM_THREADS 200

void main() {
    int i, nthreads;
    double pi, sum[NUM_THREADS];

    paso = 1.0 / (double) num_pasos;
    omp_set_num_threads(NUM_THREADS);

    const double ST = omp_get_wtime();

    #pragma omp parallel
    {
        int i, id, nthrds;
        double x;

        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();
        if (id == 0) nthreads = nthrds;

        for (i = id, sum[id] = 0.0; i < num_pasos; i = i + nthrds) {
            x = (i + 0.5) * paso;
            sum[id] += 4.0 / (1.0 + x * x);
        }
    }

    for (i = 0, pi = 0.0; i < nthreads; i++) {
        pi += sum[i] * paso;
    }

    printf("pi = (%lf)\n", pi);
    const double STOP = omp_get_wtime();
    printf("Tiempo = %lf \n", (STOP - ST));
}
```
Resultados:

<img width="806" height="374" alt="image" src="https://github.com/user-attachments/assets/9da89a19-6b2c-48b8-9620-d7e0ddbf1235" />
Se recomiendas 250 threades.

