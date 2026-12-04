# Ex3 – Hurdle Game 2D

## AIM
To develop a 2D Hurdle Game using C# programming in Unity.

## ALGORITHM

**STEP 1:** Create a new 2D project in Unity.

**STEP 2:** Add Player, Hurdles, Coins and Ground objects to the scene using 2D sprites.

**STEP 3:** Add Rigidbody2D and BoxCollider2D components to the Player.

**STEP 4:** Add suitable Collider2D components to the coins and enable the Is Trigger option.

**STEP 5:** Create two C# scripts named `Player.cs` and `Score.cs`.

**STEP 6:** Write the C# code for player movement, jumping and coin collection in `Player.cs`.

**STEP 7:** Write the score-counting and display code in `Score.cs`.

**STEP 8:** Create a Canvas and add a UI Text component to display the score.

**STEP 9:** Attach `Player.cs` to the Player object and `Score.cs` to a ScoreManager object.

**STEP 10:** Connect the ScoreManager and ScoreText references through the Unity Inspector.

**STEP 11:** Run the scene and test player movement, jumping and coin collection.

**STEP 12:** Observe the score increasing whenever the player collects a coin.

## PROGRAM

### Player.cs

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour
{
    public float speed, jumpforce;
    private Rigidbody2D rb;
    public Score cc;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float moveinp = Input.GetAxis("Horizontal");

        transform.position += new Vector3(moveinp, 0, 0)
                              * speed * Time.deltaTime;

        if (Input.GetKeyDown(KeyCode.Space) &&
            Mathf.Abs(rb.linearVelocity.y) < 0.001f)
        {
            rb.AddForce(new Vector2(0, jumpforce),
                        ForceMode2D.Impulse);
        }
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Destroy"))
        {
            cc.coincount++;
            Destroy(other.gameObject);
        }
    }
}
```

### Score.cs

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class Score : MonoBehaviour
{
    public int coincount;
    public Text value;

    void Start()
    {
    }

    void Update()
    {
        value.text = coincount.ToString();
    }
}
```

## OUTPUT

<img width="754" height="371" alt="image" src="https://github.com/user-attachments/assets/5aef5fa1-ff20-4d3d-874d-8d4ef917be04" />


## RESULT

Thus, a 2D Hurdle Game was developed successfully using C# programming in Unity, implementing player movement, jumping, coin collection and score display.
