[Projeto no drive](https://drive.google.com/drive/folders/1BP93GPgowZ3hT1WqVN88iYhbxMbgAz2Y?usp=sharing)

 [Vídeo da cena](https://drive.google.com/file/d/1G_FV1tv1cH7wtOlKFhoDN46TYX5T76d-/view?usp=sharing)

 Jenny assiste ao filme do Sonic, até que uma fenda dimensional se abre por conta do ouriço. Ela começa a pular plataformas e esquivar-se de inimigos. Eggman, o vilão, deixa cair uma esmeralda que abre uma nova fenda. Ao tocar nela, Jenny acorda e troca de filme, mas acaba dormindo novamente.

## Participantes e Responsabilidades

- **Pedro**
  - Responsável pela montagem da cena e modelagem 3D.
  - Utilizou os seguintes modelos 3D (o link para os modelos está na página de Arte e Estilo Visual):
    - Sonic e Eggman como personagens 
    - Black Uniform Woman Employee para representar Jenny White (protagonista)
    - Green Hill Zone como cenário
  - Adicionou colisões usando BoxCollider.

- **Hudson**
  - Responsável pelo código de movimentação e controle de câmera.
  - Utilizou a Cinemachine Free Look Camera para configurar a movimentação livre da câmera em torno do personagem.
  - Desenvolveu o script de movimentação:
    - Movimento com teclas **WASD**
    - Rotação com  as teclas **Q** (esquerda) e **E** (direita)
    - Pulo com a tecla Espaço

## Código de Movimentação

```csharp
using UnityEngine;

public class MovimentoRotacao : MonoBehaviour
{
    public float velocidadeMovimento = 5f;
    public float velocidadeRotacao = 200f;
    public float forcaPulo = 5f;

    private Rigidbody corpoRigido;
    private bool estaNoChao = true;

    void Start()
    {
        corpoRigido = GetComponent<Rigidbody>();
    }

    void Update()
    {
        // Movimento com WASD
        float movimentoX = 0f;
        float movimentoZ = 0f;

        if (Input.GetKey(KeyCode.W)) movimentoZ = 1f;
        else if (Input.GetKey(KeyCode.S)) movimentoZ = -1f;

        if (Input.GetKey(KeyCode.D)) movimentoX = 1f;
        else if (Input.GetKey(KeyCode.A)) movimentoX = -1f;

        Vector3 direcaoMovimento = new Vector3(movimentoX, 0f, movimentoZ).normalized;
        transform.Translate(direcaoMovimento * velocidadeMovimento * Time.deltaTime, Space.Self);
        
        // Rotação com Q e E
        if (Input.GetKey(KeyCode.Q)) transform.Rotate(Vector3.up, -velocidadeRotacao * Time.deltaTime);
        if (Input.GetKey(KeyCode.E)) transform.Rotate(Vector3.up, velocidadeRotacao * Time.deltaTime);
      
        // Pulo com Espaço
        if (Input.GetKeyDown(KeyCode.Space) && estaNoChao)
        {
            corpoRigido.AddForce(Vector3.up * forcaPulo, ForceMode.Impulse);
            estaNoChao = false;
        }
    }

    void OnCollisionEnter(Collision colisao)
    {
        // Verifica se tocou o chão
        if (colisao.contacts[0].normal.y > 0.5f)
        {
            estaNoChao = true;
        }
    }
}

```

Utilizamos diversos elementos pela fase que estão listados abaixo:

- Eggman:

- Sonic:

- Cenário:

A cena foi corrigida já que houve erros com movimentação e a colisão ocasionando no video abaixo:
