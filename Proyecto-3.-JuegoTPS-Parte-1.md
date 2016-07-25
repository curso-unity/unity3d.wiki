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

    // este update primero carga todo y despues actualiza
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
[RequireComponent(typeof(CharacterController))]
public class MovimientoRelativo : MonoBehaviour {
    [SerializeField]
    private Transform target;

    public float movimientoRapidez = 6.0f;
    public float rotRapidez = 15.0f;
    public float brincoRapidez = 15.0f;
    public float gravedad = -9.8f;
    public float velocidadTerminal = -20.0f;
    public float caidaMinima = -1.5f;

    private float rapidezVertical;
    private ControllerColliderHit contacto;

    private CharacterController controlador;
    private Animator animador;

    // Use this for initialization
    void Start()
    {
        rapidezVertical = caidaMinima;

        controlador = GetComponent<CharacterController>();
        animador = GetComponent<Animator>();
    }

    // Update is called once per frame
    void Update()
    {

        // Iniciamos con una velocidad igual a cero
        Vector3 movement = Vector3.zero;

        // moviomiento x z relativo al blanco
        float horInput = Input.GetAxis("Horizontal");
        float vertInput = Input.GetAxis("Vertical");
        if (horInput != 0 || vertInput != 0)
        {
            movement.x = horInput * movimientoRapidez;
            movement.z = vertInput * movimientoRapidez;
            movement = Vector3.ClampMagnitude(movement, movimientoRapidez);

            Quaternion tmp = target.rotation;
            target.eulerAngles = new Vector3(0, target.eulerAngles.y, 0);
            movement = target.TransformDirection(movement);
            target.rotation = tmp;

            // cambiar la direccion de movimiento
            //transform.rotation = Quaternion.LookRotation(movement);
            Quaternion direction = Quaternion.LookRotation(movement);
            transform.rotation = Quaternion.Lerp(transform.rotation,
                                                 direction, rotRapidez * Time.deltaTime);
        }
        animador.SetFloat("Speed", movement.sqrMagnitude);

        // Hacemos un raycasting para considerar las orillas y laderas
        bool hitGround = false;
        RaycastHit hit;
        if (rapidezVertical < 0 && Physics.Raycast(transform.position, Vector3.down, out hit))
        {
            float check = (controlador.height + controlador.radius) / 1.9f;
            hitGround = hit.distance <= check;  
        }

        // movimoiento en y considerando la aceleracion y el impulso
        // si ya aterrizo
        if (hitGround)
        {
            if (Input.GetButtonDown("Jump"))
            {
                rapidezVertical = brincoRapidez;
            }
            else
            {
                rapidezVertical = caidaMinima;
                animador.SetBool("Jumping", false);
            }
        }
        else
        {
            rapidezVertical += gravedad * 5 * Time.deltaTime;
            if (rapidezVertical < velocidadTerminal)
            {
                rapidezVertical = velocidadTerminal;
            }
            if (contacto != null)
            {   // 
                animador.SetBool("Jumping", true);
            }

            // 
            if (controlador.isGrounded)
            {
                if (Vector3.Dot(movement, contacto.normal) < 0)
                {
                    movement = contacto.normal * movimientoRapidez;
                }
                else
                {
                    movement += contacto.normal * movimientoRapidez;
                }
            }
        }
        movement.y = rapidezVertical;

        movement *= Time.deltaTime;
        controlador.Move(movement);
    }

    // almacenar la colicion e inicialziar
    void OnControllerColliderHit(ControllerColliderHit hit)
    {
        contacto = hit;
    }
}

```