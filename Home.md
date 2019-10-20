MyThird Robot

El robot MyThirdRobot, primeramente busca un objetivo (while(true)turnRadarRightRadians(Double.POSITIVE_INFINITY);).

Despues, tras encontrar un objetivo, calcula la posicion a la que se encuentra el objetivo, despues calcula (suponiendo un movimiento rectilineo, utilizando MRU) la posicion donde interseccionaran la bala y el propio enemigo (dado que la bala pasara x tiempo hasta llegar al objetivo se debe disparar con un giro thetha +absBearing()). En el caso de que este muy lejos se acercara mientras realiza los calculos, sino disparara a bocajarro