## Recoger cosas
En este proyecto vamos a recoger cosas, Coloca una espera y selecciona su propiedad **Is Triger** y activa la de **Ignore Raycast layer**.
```
public class RecogerCosas : MonoBehaviour {
    [SerializeField]
    private string nombre;
	// Use this for initializationvoidhhgh

        public void OnTriggerEnter(Collider otro)
    {
        Debug.Log("Articulo recogido" + nombre);
        Destroy(this.gameObject);
    }
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
	
	}
}
```
