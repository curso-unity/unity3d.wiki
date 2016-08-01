## Puerta abierta
El codigo es y enlazar a la puerta, el Fire1 definido es la tecla ctrl de la izquierda
```
public class PuertaAbierta : MonoBehaviour {
    [SerializeField]
    private Vector3 dpos;
    private bool abrir;
    public void Operate()
    {
        if (abrir)
        {
            Vector3 pos = transform.position - dpos;
            transform.position = pos;
        }else
        {
            Vector3 pos = transform.position + dpos;
            transform.position = pos;
        }
        abrir = !abrir;
    }
	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
	
	}
}
```

El otro codigo se enlaza al player y es

```
public class OperadorAbrir : MonoBehaviour {
    public float radio = 1.5f;
	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
        if (Input.GetButtonDown("Fire1"))
        {
            Collider[] hitColliders = Physics.OverlapSphere(transform.position, radio);
            foreach(Collider hitCollider in hitColliders)
            {
                Vector3 direccion = hitCollider.transform.position - transform.position;
                if(Vector3.Dot(transform.forward, direccion) > 0.5f)
                {
 hitCollider.SendMessage("Operate", SendMessageOptions.DontRequireReceiver);
                }
               
            }
        }
	}
}

```