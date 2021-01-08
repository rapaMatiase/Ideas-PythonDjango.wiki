

## Parte 1 - Creando el modelo

Crearemos un modelo que lo utilizaremos para todo el ejemplo. Aca el alumno deberia hacer una pausa de la lectura y proponer por su cuenta una soucion para las clases que formaria una list to do. 

Basicamente un pagina esta formada por listas, sus items, los usuario y sus colaboradores. La parte del usurio y sus colaboradores lo resolveremos mas adelante. 

```python
class TodoList(models.Model):
   list_name = models.CharField(max_length=30, default="No name")
   is_open = models.BooleanField(default = True)
   detail = models.CharField(max_length=250, default="Here you can write your goals")
   date_create = models.DateTimeField(auto_now_add=True)
   date_expire = models.DateTimeField()
```