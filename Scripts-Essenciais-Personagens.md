Scripts essenciasi para os personagens jogáveis do jogo
# Movimentação do Personagem
```C#
movimentacao
 private void Awake()
    {
        BancoDeDados bancoDeDados = new BancoDeDados();
        bancoDeDados.CriarBanco();
    }

    void Start()
    {
        anim = GetComponent<Animator>();
        rb = GetComponent<Rigidbody>();

        velocidade = veloAndando;
        Carregar(id);
    }

    void Update()
    {
        HandleMovement();
        HandleActions();
        HandleSavingAndDeleting();
    }

    private void HandleMovement()
    {
        Andar();
        Correr();
        Pular();
        Rotacao();
    }

    private void HandleActions()
    {
        Farpar();
    }

    private void HandleSavingAndDeleting()
    {
        if (Input.GetKeyDown(KeyCode.L))
        {
            Salvar(id);
            Debug.Log("Salvou");
        }

        if (Input.GetKeyDown(KeyCode.O))
        {
            Deletar(id);
            Debug.Log("Deletou");
        }
    }

    private void Andar()
    {
        inputX = Input.GetAxis("Horizontal");
        inputZ = Input.GetAxis("Vertical");

        if (Camera.main != null)
        {
            Vector3 forward = Camera.main.transform.forward;
            forward.y = 0;
            forward.Normalize();

            Vector3 right = Camera.main.transform.right;
            right.y = 0;
            right.Normalize();

            direcao = (forward * inputZ + right * inputX).normalized;

            anim.SetFloat("inputX", inputX);
            anim.SetFloat("inputY", inputZ);

            if (direcao.magnitude >= 0.1f)
            {
                transform.Translate(direcao * velocidade * Time.deltaTime, Space.World);
            }
        }
        else
        {
            Debug.Log("Camera.main não foi encontrada.");
        }
    }

    private void Rotacao()
    {
        float mouseXInput = Input.GetAxis("Mouse X");
        transform.Rotate(0f, mouseXInput * rotationSpeed, 0f);
    }

    private void Correr()
    {
        // Verifica se o shift está pressionado e se o inputZ (frente) é positivo
        if (Input.GetKey(KeyCode.LeftShift) && inputZ > 0)
        {
            velocidade = veloCorrendo;
            anim.SetBool("correndo", true);
            anim.SetBool("andando", false);
        }
        else
        {
            velocidade = veloAndando;
            anim.SetBool("correndo", false);
        }
    }

    public void Pular(float multiplicador = 1f)
    {
        Vector3 escalaAtual = transform.localScale;

        float tamanhoVerificado =
            groundCheckSize * Mathf.Max(escalaAtual.x, escalaAtual.y, escalaAtual.z);
        Vector3 posicaoVerificada = Vector3.Scale(groundCheckPosition, escalaAtual);

        var groundcheck = Physics.OverlapSphere(
            transform.position + posicaoVerificada,
            tamanhoVerificado,
            layermask
        );

        isGrounded = groundcheck.Length != 0;

        anim.SetBool("pulo", !isGrounded);
        if (isGrounded && Input.GetButtonDown("Jump"))
        {
            rb.AddForce(transform.up * forcaPulo * multiplicador, ForceMode.Impulse);
            GameObject somChefeMorreu = GameObject.FindWithTag("sompulo");
            if (somChefeMorreu != null)
            {
                AudioSource audioSource = somChefeMorreu.GetComponent<AudioSource>();
                if (audioSource != null)
                {
                    audioSource.Play();
                }
            }
        }
    }

    private void Farpar()
    {
        if (Input.GetKeyDown(KeyCode.T))
        {
            anim.SetTrigger("emote1");
        }
    }

    private void OnDrawGizmos()
    {
        Vector3 escalaAtual = transform.localScale;

        float tamanhoVerificado =
            groundCheckSize * Mathf.Max(escalaAtual.x, escalaAtual.y, escalaAtual.z);
        Vector3 posicaoVerificada = Vector3.Scale(groundCheckPosition, escalaAtual);

        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(transform.position + posicaoVerificada, tamanhoVerificado);
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("voltar"))
        {
            StartCoroutine(Voltar());
        }
    }

    public IEnumerator Voltar()
    {
        veloAndando = 0;
        veloCorrendo = 0;
        animatorFade.SetTrigger("fechar");
        yield return new WaitForSeconds(2f);
        SceneManager.LoadScene("CenaInicial");
    }

    public void SomPassos()
    {
        somPassos.PlayOneShot(audiosPassos[Random.Range(0, audiosPassos.Length)]);
    }

    public void SomIdle()
    {
        somIdle.PlayOneShot(audiosIdle[Random.Range(0, audiosIdle.Length)]);
    }

```
O código gerencia a movimentação, ações e interações de um personagem jogável no Unity. No início, o script configura o banco de dados e carrega os dados do personagem. A movimentação do personagem é controlada pelas entradas horizontais e verticais, ajustando a direção com base na posição da câmera. O personagem pode andar e correr, sendo que a corrida é ativada quando o jogador segura a tecla "LeftShift". O personagem também pode rotacionar com base no movimento do mouse no eixo X. Para pular, o script verifica se o personagem está no chão usando um OverlapSphere e, se estiver, o jogador pode acionar o pulo com a tecla de pulo. Além disso, ao pressionar a tecla "T", o personagem executa um emote específico. Em relação a salvar e deletar, o script permite que os dados sejam salvos ou deletados ao pressionar as teclas "L" e "O", respectivamente. Também há sons para os passos e ociosidade, que são tocados aleatoriamente dependendo da ação do personagem. Quando o personagem entra em colisão com um objeto marcado como "voltar", o script faz a transição para a cena inicial, desativando a movimentação e acionando uma animação de fade. Para ajudar na visualização de colisões, o código desenha uma esfera vermelha com Gizmos, representando a área de verificação de colisão com o chão. Em resumo, o código oferece um controle completo para o personagem jogável, incluindo movimentação, animações, interações e transições de cena, com suporte para salvar e deletar dados do jogador.

# Balançar Linguada
```C#
linguada
 void Start()
    {
        animator = GetComponent<Animator>();
        rb = GetComponent<Rigidbody>();

        // Configura a curva de largura da linha
        lr.widthCurve = tongueWidthCurve;
        lr.widthMultiplier = tongueWidthMultiplier;
    }

    void LateUpdate()
    {
        DrawRope();
    }

    void Update()
    {
        if (Input.GetKeyDown(swingKey))
            StartSwing();
        if (Input.GetKeyUp(swingKey))
            StopSwing();

        if (isPulling)
        {
            PullPlayer();
            animator.SetBool("voar", true); // Ativa a animação de swing
        }
        else
        {
            animator.SetBool("voar", false); // Desativa a animação de swing
        }
    }

    private void StartSwing()
    {
        RaycastHit hit;

        Vector3 offset = cam.forward * forwardOffset + cam.up * upwardOffset;
        Vector3 rayOrigin = cam.position + offset;

        if (Physics.Raycast(rayOrigin, cam.forward, out hit, maxSwingDistance, whatIsGrappleable))
        {
            swingPoint = hit.point;
            isPulling = true;
            somLinguada.Play();

            lr.positionCount = 2;
            currentGrapplePosition = gunTip.position;
        }
    }

    void StopSwing()
    {
        lr.positionCount = 0;
        isPulling = false;
    }

    void PullPlayer()
    {
        // Calcula a direção e a força para puxar o jogador
        Vector3 direction = (swingPoint - player.position).normalized;
        rb.velocity = direction * pullSpeed;

        // Se o jogador chegou no ponto de acerto, para de puxar
        if (Vector3.Distance(player.position, swingPoint) < 1.0f)
        {
            StopSwing();
            rb.velocity = Vector3.zero; // Para o movimento
        }
    }

    void DrawRope()
    {
        if (!isPulling)
            return;

        currentGrapplePosition = Vector3.Lerp(
            currentGrapplePosition,
            swingPoint,
            Time.deltaTime * 8f
        );

        lr.SetPosition(0, gunTip.position);
        lr.SetPosition(1, swingPoint);
    }
```
O código gerencia a mecânica de uma língua (ou corda) usada para balançar e puxar o jogador para diferentes pontos, permitindo que o personagem se mova para áreas inacessíveis. No início, o script configura o Animator e o Rigidbody do jogador, além de definir a curva de largura da linha da língua e o multiplicador da largura. No método LateUpdate, ele chama a função que desenha a linha, enquanto no Update, ele verifica se o jogador pressionou ou soltou a tecla para iniciar ou parar o balançar.

Ao pressionar a tecla de balançar (arma de grappling), o código faz um Raycast para detectar um ponto onde a língua pode se prender. Se a colisão for bem-sucedida, o ponto de balançar é definido e o movimento de puxar começa, com o som sendo tocado. A linha da língua é desenhada com o LineRenderer, e o jogador é puxado até o ponto de balançar, com a velocidade sendo controlada. Quando o jogador chega no ponto de balançar, o movimento é interrompido. Se o jogador soltar a tecla de balançar, a língua é recolhida e a linha é removida.

O movimento da língua é suavizado pela função Vector3.Lerp, fazendo a linha se mover suavemente do ponto atual para o ponto de balançar. A animação de voo é ativada enquanto o jogador estiver balançando e é desativada quando ele parar de balançar.

Em resumo, o script implementa uma mecânica de grappling para balançar e puxar o personagem, controlando tanto a física do movimento quanto a visualização da linha com o LineRenderer, além de gerir as animações e os sons associados ao movimento.

# Vida do Personagem
```C#
vida
 void Start()
    {
        vidaInicial = vidaAtual;
        animator = GetComponent<Animator>();
        rb = GetComponent<Rigidbody>();
        vidaAnterior = Mathf.Ceil(vidaAtual); // Inicializa a vidaAnterior com o valor inteiro mais próximo de vidaAtual
    }

    void Update()
    {
        AtualizarCorações();
    }

    private void AtualizarCorações()
    {
        for (int i = 0; i < corações.Length; i++)
        {
            if (i < numMaximoCorações)
            {
                corações[i].sprite = (i < vidaAtual) ? coraçãoCheio : coraçãoVazio;
                corações[i].enabled = true;
            }
            else
            {
                corações[i].enabled = false;
            }
        }

        // Verifica se a vidaAtual perdeu exatamente 1 unidade cheia de vida
        if (Mathf.FloorToInt(vidaAtual) < Mathf.FloorToInt(vidaAnterior))
        {
            animatorCoracao.SetTrigger("tomou"); // Aciona a animação
            vidaAnterior = Mathf.Floor(vidaAtual); // Atualiza a vidaAnterior para o valor inteiro mais próximo de vidaAtual
        }
    }

    public void ReceberDano(int dano)
    {
        vidaAtual -= dano;
        vidaAtual = Mathf.Clamp(vidaAtual, 0, numMaximoCorações); // Garante que a vida esteja dentro dos limites
        somDor.Play();
        Debug.Log("Vida do personagem: " + vidaAtual);
        animator.SetBool("caiu", true); // Ativa animação de queda
        Invoke("ResetouCaiu", 2); // Reseta a animação de queda após 2 segundos
        
        if (vidaAtual <= 0)
        {
            animator.SetTrigger("nocaute");
                     
        }
    }

     public void ResetouCaiu()
    {
        // Reseta a animação de queda do jogador
        animator.SetBool("caiu", false);
    }
```
O código gerencia a vida de um personagem no jogo, exibindo corações na interface de usuário para representar a quantidade de vida restante e acionando animações relacionadas a danos e quedas.

No início (`Start`), o valor da vida atual é inicializado, juntamente com a animação e o `Rigidbody` do personagem. A variável `vidaAnterior` é definida como o valor arredondado de `vidaAtual` para permitir a verificação de mudanças na vida. O método `Update` chama a função `AtualizarCorações` a cada frame para atualizar a interface de usuário.

A função `AtualizarCorações` percorre os corações na interface e os atualiza de acordo com a vida atual. Quando a vida do personagem diminui em 1 unidade, a animação de "tomou dano" é acionada, e `vidaAnterior` é atualizada. O número máximo de corações é respeitado, e corações extras são desativados.

A função `ReceberDano` é responsável por reduzir a vida do personagem ao ser chamado com um valor de dano. Ela garante que a vida não ultrapasse os limites definidos (0 e o número máximo de corações) e toca um som de dor. Quando a vida do personagem chega a 0, uma animação de "nocaute" é acionada. Se a vida for maior que 0, a animação de queda é ativada e, após 2 segundos, a animação é resetada pela função `ResetouCaiu`.

Em resumo, o código gerencia a vida do personagem, mostrando visualmente a quantidade de vida com corações e reagindo a danos com animações e sons, além de garantir que a vida não caia abaixo de 0.

# Ações do Personagem

```C#
açoes  void Start()
    {
        animator = GetComponent<Animator>();
        if (animator == null)
        {
            Debug.LogError("Animator não encontrado no objeto.");
        }
    }

    void Update()
    {
        // Entrada do jogador para ações
        if (Input.GetKeyDown(KeyCode.Mouse0))
        {
            if (PodeDarSoco())
            {
                animator.SetTrigger("soco");
            }
        }

        if (Input.GetKeyDown(KeyCode.E))
        {
            animator.SetTrigger("chute");
        }

        if (Input.GetKeyDown(KeyCode.T))
        {
            animator.SetTrigger("emote1");
        }

        if (Input.GetKeyDown(KeyCode.Q))
        {
            IniciarDesvio();
        }
    }

    void IniciarDesvio()
    {
        estadesviando = true;
        animator.SetTrigger("desvio");
        StartCoroutine(PararDesvioDepoisTempo(1.2f)); // Supondo que o desvio dura 2 segundos
    }

    private IEnumerator PararDesvioDepoisTempo(float tempo)
    {
        yield return new WaitForSeconds(tempo);
        estadesviando = false;
    }

    public bool EstaDesviando()
    {
        return estadesviando;
    }

    public void DarDanoCapanga()
    {
        EncontrarCapangaMaisProximo();
        if (capangaSegueEMorre != null)
        {
            float distancia = Vector3.Distance(
                transform.position,
                capangaSegueEMorre.transform.position
            );
            if (podeMatarCapanga && distancia <= distAtaque)
            {
                capangaSegueEMorre.ReceberDanoCapanga(1);
                podeMatarCapanga = false;
            }
        }
    }

    public void ResetarPodeMatarCapanga()
    {
        podeMatarCapanga = true;
    }

    private void EncontrarCapangaMaisProximo()
    {
        GameObject[] capangas = GameObject.FindGameObjectsWithTag("capanga");
        Transform capangaTransformMaisProximo = null;
        float menorDistancia = Mathf.Infinity;

        foreach (GameObject capanga in capangas)
        {
            float distancia = Vector3.Distance(transform.position, capanga.transform.position);
            if (distancia < menorDistancia)
            {
                menorDistancia = distancia;
                capangaTransformMaisProximo = capanga.transform;
            }
        }

        if (capangaTransformMaisProximo != null)
        {
            capangaSegueEMorre = capangaTransformMaisProximo.GetComponent<CapangaSegueEMorre>();
        }
    }

    public void SomSocoeChute()
    {
        somSoco.Play();
    }
```
O código descreve um sistema de ações de combate para o personagem, incluindo animações associadas a socos, chutes, emotes, desvios e ataques a capangas. No início, o método Start obtém o componente Animator e verifica se ele está presente, gerando um erro no console se não for encontrado. No método Update, são verificadas as entradas do jogador: se o botão esquerdo do mouse é pressionado, a animação de soco é acionada, mas apenas se o método PodeDarSoco() retornar true. A tecla E aciona a animação de chute, a tecla T ativa um emote específico e a tecla Q inicia o desvio, que aciona a animação de desvio e começa uma corrotina para interromper o desvio após 1,2 segundos. O desvio é controlado pela variável estadesviando, que é definida como false após o término do desvio. No que se refere aos capangas, quando o jogador executa um soco ou chute, o método DarDanoCapanga é chamado. Ele encontra o capanga mais próximo usando a função EncontrarCapangaMaisProximo, calcula a distância até ele e, se o capanga estiver dentro do alcance do ataque, aplica dano através do método ReceberDanoCapanga. A variável podeMatarCapanga controla a possibilidade de atacar o capanga e, após o ataque, a função ResetarPodeMatarCapanga é chamada para permitir futuros ataques. O som do soco ou chute é tocado quando a respectiva ação é executada, utilizando o método SomSocoeChute. A flag estadesviando indica se o personagem está em desvio no momento. Esse sistema cria uma mecânica de combate onde o jogador pode atacar, desviar e interagir com os capangas no jogo, com animações e sons que respondem às ações do jogador.

# Ganhar Vida
```C#
private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            VidaPersonagem vidaPersonagem = other.gameObject.GetComponent<VidaPersonagem>();

            if (vidaPersonagem == null)
            {
                return;
            }

            if (vidaPersonagem.vidaAtual <= 2)
            {
                vidaPersonagem.vidaAtual += 1;

                GameObject prefab = Resources.Load<GameObject>("cura");
                if (prefab != null)
                {
                    Instantiate(prefab, transform.position, Quaternion.identity);
                    Debug.Log("Prefab instanciado com sucesso!");
                }
                else
                {
                    Debug.LogWarning("Prefab 'cura' não encontrado em Resources!");
                }

                GameObject sireneObj = GameObject.FindWithTag("curasom");
                if (sireneObj != null)
                {
                    AudioSource sireneAudio = sireneObj.GetComponent<AudioSource>();
                    if (sireneAudio != null)
                    {
                        sireneAudio.Play();
                    }
                }

                Destroy(gameObject);

                if (transform.parent != null)
                {
                    Destroy(transform.parent.gameObject);
                }
            }
        }
    }
```
O script implementa uma lógica para um objeto no jogo que fornece cura ao jogador quando ele entra em sua área de detecção. O método OnTriggerEnter(Collider other) é acionado sempre que outro objeto entra no trigger do objeto ao qual esse script está anexado.

Primeiro, o método verifica se o objeto que entrou no trigger tem a tag "Player". Caso positivo, ele tenta obter o componente VidaPersonagem do jogador para acessar informações sobre a vida do personagem. Se o componente não for encontrado (indicando que o objeto não tem um script de vida), o método é encerrado.

Se o jogador tiver menos ou igual a 2 pontos de vida, o script aumenta a vida em 1 e realiza uma série de ações adicionais. Ele tenta carregar um prefab chamado "cura" da pasta Resources. Se o prefab for encontrado, é instanciado na posição do objeto com o script, e uma mensagem de sucesso é registrada no console. Caso contrário, uma mensagem de aviso é exibida no console informando que o prefab não foi localizado.

Em seguida, o script busca um objeto com a tag "curasom", presumivelmente associado a um som de cura. Se o objeto for encontrado e possuir um componente AudioSource, o som é reproduzido.

Após essas ações, o objeto responsável pela cura é destruído com Destroy(gameObject). Caso esse objeto tenha um objeto pai, o script também destrói o objeto pai usando Destroy(transform.parent.gameObject).

Em resumo, o script serve para implementar uma lógica de cura ao jogador, com efeitos visuais e sonoros, garantindo que as ações só ocorram se o jogador estiver abaixo de um limite de vida e que os objetos de cura sejam removidos após o uso.