# Introducción a los Juegos Third Person Shutter

Aqui veremos los juegos TPS

#Creación del movimiento orbital.
Vas a generar  un nuevo script y lo vas a enlazar a la camara. Al script le vas a dar de nombre **MovimientoOrbital*. El script completo es el siguiente. En este caso vas a ligar el **slot** al **Player**

```
public class CamaraOrbital : MonoBehaviour {
    [SerializeField]
    private Transform blanco;

    public float rotSpeed = 1.5f;

    private float _rotY;
    private Vector3 _offset;

    // Use this for initialization
    void Start()
    {
        _rotY = transform.eulerAngles.y;
        _offset = blanco.position - transform.position;
    }

    // Update is called once per frame
    void LateUpdate()
    {
        float horInput = Input.GetAxis("Horizontal");
        if (horInput != 0)
        {
            _rotY += horInput * rotSpeed;
        }
        else
        {
            _rotY += Input.GetAxis("Mouse X") * rotSpeed * 3;
        }

        Quaternion rotation = Quaternion.Euler(0, _rotY, 0);
        transform.position = blanco.position - (rotation * _offset);
        transform.LookAt(blanco);
    }
}
```

## Creacion del movimiento Relativo
En este caso vas a generar un script que se llame **MovimientoRelativo** y lo vas a enlazar a lo que es el obejto **Player** y en el slot que se genera vas a soltar al objeto **Camara**, si te fijas es lo opuesto al anterior.. El código completo es:

```

```