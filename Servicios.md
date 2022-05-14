###  Servicios en Educacion, Experiencias, Usuarios y Skilles
En este apartado explicaremos el servicio de educacion como funciona.
El arvhivo del servicio de Educacion se llama _educacion.service.ts_, en el tenemos varios metodos en el cual cada metodo se encarga de hacer una iteraccion con nuestras APIs cada iteraccion se realiza con los siguientes VERBOS :POST, PUT, GET, DELETE.

Cada accion de nuestro Front equivale a consumir un servicio y que este haga la consulta https con los verbos mencionados.
<img width="932" alt="image" src="https://user-images.githubusercontent.com/86896491/168445177-906a4e21-a144-404e-8513-03540defbdf9.png">

Dichas acciones en nuestra aplicacion estan relacionadas de la siguiente manera en base a la figura anterior:
1. El boton mas realiza una accion de agregado en nuestra API y BD, esto lo hace con la peticion http POST.
2. Mostrar todos los item lo hace realizando una peticion http GET.
3. El boton del lapiz hace una accion de edicion de lo que existe es decir usamos una peticion http PUT.
4. El boton de eliminar hace una peticion http de DELETE. 

En las estructuras de nuestros metodos utilzamos variables Observable esto nos permite realizar acciones asincronicas, es decir realiza un cambio cuando detecta un cambio en la aplicacion. A continuacion mostramos una estructura de una funcion para traer informacion GET y otra para agregar POST.

```
getServiceEdus():Observable<EDU[]>{
console.log("entramos en el servcio getExps");
return this.http.get<EDU[]>(this.APIuriget)
}
```

```
serviAddEdu(ENTRADA:EDU):Observable<EDU>{
return this.http.post<EDU>(this.APIuripost,ENTRADA,httpOptions);
}
```

