La ultima semana de la tecnología 1, lo ultimo que se hizo fue 
integrar todo lo que se hizo a lo largo de las diferentes semanas. Se logro bajar el mareo con el siguiente fragmento de código:

``` C#
void Update () {
    transform.position = 
        Vector3.SmoothDamp(transform.position, 
           player.transform.position + offset, ref velocity, 0.7F);
    transform.rotation = player.transform.rotation;
}
```

Se generó un video demo con un usuario ajeno al curso, para que indicara como le pareció la experiencia y si mareaba o no, comparando con versiones anteriores.

[Acá se puede encontrar el video](https://youtu.be/745fVgVPO-Y)

Como  trabajo futuro, planeo integrar controles a partir de un timón y pedales, para hacer más inmersiva la experiencia.