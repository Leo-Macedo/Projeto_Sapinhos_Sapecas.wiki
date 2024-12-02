Scripts essenciais capangas e chefõs utilizados em várias fases

# Capangas
## Capanga Segue Player e Morre
```C#
 void Start()
    {
        player = GameObject.FindGameObjectWithTag("Player");
        ficarInvisivel = player.GetComponent<FicarInvisivel>();

        // Inicializa o NavMeshAgent
        navMeshAgent = GetComponent<NavMeshAgent>();
        animatorvilao = GetComponent<Animator>();

        rb = GetComponent<Rigidbody>();

        vidaPersonagem = player.GetComponent<VidaPersonagem>();
        VidaInicial = Vida;
        // Inicializa a vida do vilão e configura o slider
        slidervidavilao.maxValue = Vida;
        slidervidavilao.value = Vida;
    }

    void Update()
    {
        // Encontrar o jogador mais próximo e seguir
        EncontrarPlayerMaisProximo();
        SeguirEanimar();
        if (ficarInvisivel != null)
        {
            PatrulharVerificar();
        }
        if (Vida <= 0)
        {
            StartCoroutine(VilaoMorreu());
        }
    }

    private void EncontrarPlayerMaisProximo()
    {
        GameObject[] jogadores = GameObject.FindGameObjectsWithTag("Player");
        Transform jogadorMaisProximo = null;
        float menorDistancia = Mathf.Infinity;

        foreach (GameObject jogador in jogadores)
        {
            Vector3 posicaoPlayer = jogador.transform.position;
            Vector3 posicaoCapanga = transform.position;

            // Calcula a distância no plano XZ
            float distanciaHorizontal = Vector3.Distance(
                new Vector3(posicaoCapanga.x, 0, posicaoCapanga.z),
                new Vector3(posicaoPlayer.x, 0, posicaoPlayer.z)
            );

            if (distanciaHorizontal < menorDistancia)
            {
                menorDistancia = distanciaHorizontal;
                jogadorMaisProximo = jogador.transform;
                vidaPersonagemMaisProxima = jogador.GetComponent<VidaPersonagem>(); // Armazena o VidaPersonagem do jogador mais próximo
            }
        }

        if (jogadorMaisProximo != null)
        {
            // Atualiza o destino do NavMeshAgent para seguir o jogador
            navMeshAgent.SetDestination(jogadorMaisProximo.position);

            // Verifica a distância entre o capanga e o jogador diretamente
            float distanciaAtaque = Vector3.Distance(
                transform.position,
                jogadorMaisProximo.position
            );

            if (distanciaAtaque <= distAtaque && podeAtacar && !morreu)
            {
                podeAtacar = false;
                animatorvilao.SetTrigger("ataque"); // Impede novos ataques até o intervalo terminar
            }
        }
    }

    public void DanoNoPlayer()
    {
        if (vidaPersonagemMaisProxima != null)
        {
            Vector3 posicaoPlayer = vidaPersonagemMaisProxima.transform.position;
            Vector3 posicaoCapanga = transform.position;

            // Verifica se o jogador está na mesma faixa de altura (ajuste o valor de 1.0f conforme necessário)
            if (Mathf.Abs(posicaoPlayer.y - posicaoCapanga.y) < 1.0f)
            {
                vidaPersonagemMaisProxima.vidaAtual -= danoNoPlayer;
                Debug.Log(
                    "Atacando o jogador! Vida restante: " + vidaPersonagemMaisProxima.vidaAtual
                );
            }
            else
            {
                Debug.Log("Jogador fora da faixa de altura para ataque.");
            }

            if (zida)
            {
                GameObject perseguirObj = GameObject.FindWithTag("perseguir");
                if (perseguirObj != null)
                {
                    AudioSource perseguirAudio = perseguirObj.GetComponent<AudioSource>();
                    if (perseguirAudio != null && perseguirAudio.isPlaying)
                    {
                        perseguirAudio.Stop();
                    }
                }
            }
        }
        Invoke("ResetarAtaque", 5f); // Permite o próximo ataque após 5 segundos
    }

    private void SeguirEanimar()
    {
        // Controla a animação de andar/parar com base na velocidade do NavMeshAgent

        if (navMeshAgent.velocity != Vector3.zero)
        {
            animatorvilao.SetBool("andando", true); // Define o parâmetro "andando" como true
        }
        else
        {
            animatorvilao.SetBool("andando", false); // Define o parâmetro "andando" como false
        }
    }

    private void ResetarAtaque()
    {
        podeAtacar = true; // Permite que o capanga ataque novamente
    }

    // Receber dano e atualizar o slider
    public void ReceberDanoCapanga(int dano)
    {
        Vida -= dano;
        if (animatorvilao != null)
        {
            animatorvilao.SetBool("caiu", true);
        }
        Invoke("Resetou", 2);
        somDor.Play();

        if (melo)
        {
            GameObject prefab = Resources.Load<GameObject>("GosmaMelo");
            Instantiate(prefab, ponto.position, Quaternion.identity);
        }
        else if (zida)
        {
            GameObject prefab = Resources.Load<GameObject>("GosmaZida");
            Instantiate(prefab, ponto.position, Quaternion.identity);
        }
        else if (edmundo)
        {
            GameObject prefab = Resources.Load<GameObject>("GosmaEdmundo");
            Instantiate(prefab, ponto.position, Quaternion.identity);
        }
    }

    // Lógica quando o vilão morre
    public IEnumerator VilaoMorreu()
    {
        if (navMeshAgent != null)
        {
            navMeshAgent.isStopped = true;
            navMeshAgent.speed = 0f;
        }

        if (animatorvilao != null)
        {
            animatorvilao.SetBool("caiu", false);
            animatorvilao.SetBool("nocaute", true);
        }
        rb.constraints = RigidbodyConstraints.FreezeAll;
        morreu = true;
        CANVASVIDADOCARLAO.SetActive(false);
        capangamorreu.Play();
        yield return new WaitForSeconds(3f);
        GameObject prefab = Resources.Load<GameObject>("capangamorreu");
        Instantiate(prefab, transform.position, Quaternion.Euler(-90, 0, 0)); // Rotação de 90 graus no eixo Y
        yield return new WaitForSeconds(0.1f);
        Destroy(gameObject);
        TentarInstanciarPrefab();
    }

    private void TentarInstanciarPrefab()
    {
        
        float chance = Random.Range(0f, 1f);

        
        if (chance <= 0.25f)
        {
            GameObject prefab = Resources.Load<GameObject>("vida");

            float diferençaY = 27.37f - 26.76837f;

            Instantiate(prefab, new Vector3(transform.position.x, transform.position.y + diferençaY, transform.position.z), Quaternion.identity);
            Debug.Log("Prefab instanciado com sucesso!");
            
            
        }
       
    }

    public void Resetou()
    {
        if (animatorvilao != null)
        {
            animatorvilao.SetBool("caiu", false);
        }
    }

    public void PatrulharVerificar()
    {
        if (ficarInvisivel != null)
        {
            if (ficarInvisivel.isInvisible)
            {
                Patrulhar(); // Patrulha se o jogador estiver invisível
            }
            else
            {
                EncontrarPlayerMaisProximo();
                SeguirEanimar();
            }
        }
    }

    private void Patrulhar()
    {
        // Faz o capanga patrulhar pelos waypoints
        if (waypoints.Length > 0)
        {
            navMeshAgent.speed = patrolSpeed; // Define a velocidade de patrulha
            navMeshAgent.SetDestination(waypoints[currentWaypointIndex].position);

            // Verifica se chegou ao waypoint atual e muda para o próximo
            if (navMeshAgent.remainingDistance < 0.5f)
            {
                currentWaypointIndex = (currentWaypointIndex + 1) % waypoints.Length;
            }

            if (navMeshAgent.velocity != Vector3.zero)
            {
                animatorvilao.SetBool("andando", true); // Define a animação "andando" como verdadeira
            }
            else
            {
                animatorvilao.SetBool("andando", false); // Define a animação "andando" como falsa
            }
        }
    }
```
O código define o comportamento de um capanga em um jogo, incluindo sua movimentação, ataque e morte, interações com o jogador e patrulhamento em áreas específicas. 

### **Componentes e Inicialização:**
- No método `Start()`, o capanga encontra o jogador, inicializa o `NavMeshAgent` (para movimentação), o `Animator` (para animações) e o `Rigidbody` (para física). Além disso, o capanga obtém informações sobre a vida do personagem jogador e inicializa o slider de vida do vilão.

### **Comportamento e Movimentação:**
- O capanga segue o jogador mais próximo, usando `NavMeshAgent` para definir seu destino. A cada atualização, ele verifica a distância entre ele e o jogador e se está dentro do alcance para atacar. Caso a distância seja adequada e o capanga não esteja morto, ele executa a animação de ataque e impede novos ataques até o reset.

### **Ataque e Interações:**
- O método `DanoNoPlayer()` permite que o capanga cause dano ao jogador se ele estiver dentro da faixa de ataque. A animação de ataque é acionada, e a vida do jogador é reduzida.
- Quando o capanga recebe dano, o método `ReceberDanoCapanga()` é chamado. Isso faz com que a vida do capanga seja reduzida e uma animação de queda seja ativada. Dependendo de variáveis específicas (`melo`, `zida`, `edmundo`), o capanga pode instanciar efeitos especiais relacionados a esses estados.

### **Morte do Vilão:**
- Quando a vida do capanga chega a zero, o método `VilaoMorreu()` é chamado. Ele para o movimento, desativa a animação de queda e ativa a animação de morte (`nocaute`). Após um tempo, o capanga morre, e um prefab de "morte" é instanciado. O capanga é então destruído após a animação.
### **Instanciar Vida**
- O método TentarInstanciarPrefab é usado para verificar se um prefab de vida será instanciado na posição de um capanga morto. Ele começa gerando um número aleatório entre 0 e 1 utilizando Random.Range(0f, 1f), que representa a chance de 0% a 100%. Se esse número for menor ou igual a 0,25 (25% de chance), o método carrega um prefab chamado "vida" a partir da pasta Resources. Depois, ajusta a posição vertical do prefab adicionando a diferença calculada entre dois valores no eixo Y (27.37 e 26.76837) à posição do capanga. Finalmente, o prefab é instanciado na posição ajustada e uma mensagem de debug confirma o sucesso da ação. Caso contrário, nada acontece. Esse método é útil para adicionar aleatoriedade ao jogo, dando ao jogador uma chance limitada de obter uma recompensa ao derrotar um capanga.

### **Patrulhamento:**
- Se o jogador estiver invisível, o capanga patrulha pela área, indo de waypoint em waypoint, alterando sua velocidade para `patrolSpeed`. O capanga também altera a animação de "andando" conforme sua movimentação.

### **Visibilidade e Comportamento:**
- O capanga verifica se o jogador está invisível usando o componente `FicarInvisivel`. Caso o jogador esteja invisível, ele entra no modo de patrulha. Caso contrário, ele segue o jogador.

Em resumo, o capanga tem várias funcionalidades, incluindo a busca pelo jogador mais próximo, ataques, reação a dano, morte e patrulhamento quando necessário. Ele utiliza animações para cada ação, como andar, atacar, cair e morrer, além de interagir com diferentes estados do jogador (visibilidade, dano, etc.).

## Nascer Capanga

```C#
nascercapanga
private void Start()
    {
        vidaVilao = vilao.GetComponent<VidaVilao>();
        vidaPersonagem = player.GetComponent<VidaPersonagem>();
        InvokeRepeating("SpawnCapanga", 1, tempo);
    }
    
    public void SpawnCapanga()
    {
     if(!vidaVilao.morreuvilao)  
     {
        Quaternion valorRotacao = Quaternion.Euler(0f, 90f, 0f);
        int r = Random.Range(0, spawnpoints.Length);
        GameObject Capanga = Instantiate(capanga, spawnpoints[r].position, valorRotacao);
        Capanga.tag = "capanga";
     }
     else
     Debug.Log("CHEGA DE NASCER CAPANGA");
    }
```
O código fornecido gerencia o nascimento dos capangas no jogo. Inicialmente, ele obtém referências aos componentes `VidaVilao` do vilão e `VidaPersonagem` do jogador. Com isso, o script utiliza o `InvokeRepeating` para chamar o método `SpawnCapanga()` a cada intervalo de tempo determinado pela variável `tempo`, iniciando após 1 segundo. Dentro do método `SpawnCapanga()`, é feita uma verificação para garantir que o vilão ainda esteja vivo, usando o valor da variável `morreuvilao` do vilão. Se o vilão estiver morto, o spawn dos capangas é interrompido e uma mensagem é exibida no console. Caso contrário, um ponto de spawn é escolhido aleatoriamente a partir do array `spawnpoints`, e um capanga é instanciado nessa posição com uma rotação de 90 graus no eixo Y. Esse capanga é então marcado com a tag `"capanga"` para facilitar sua identificação em outros scripts. Dessa forma, o script garante que os capangas sejam gerados enquanto o vilão estiver vivo e interrompe a geração quando o vilão morre.

# Chefões
## Fase 1 - Prédio - Melo
```C#
vidavilao
 void Start()
    {
        // Pegar animator e outros componentes
        animatorvilao = GetComponent<Animator>();
        agentvilao = GetComponent<NavMeshAgent>();
        rb = GetComponent<Rigidbody>();

        vidaPersonagem = player.GetComponent<VidaPersonagem>();
        VidaInicial = Vida;
        // Inicializa a vida do vilão e configura o slider
        slidervidavilao.maxValue = Vida;
        slidervidavilao.value = Vida;
    }

    // Receber dano e atualizar o slider
    public void ReceberDanoVilao(int dano)
    {
        Vida -= dano;
        if (animatorvilao != null)
        {
            animatorvilao.SetBool("caiu", true);
        }
        Invoke("Resetou", 2);
        somDor.Play();

        if (edmundo)
        {
            GameObject prefab = Resources.Load<GameObject>("GosmaEdmundo");
            Instantiate(prefab, ponto.position, Quaternion.identity);
        }

        if (vidaPersonagem.vidaAtual <= 0)
        {
            rb.constraints = RigidbodyConstraints.FreezeAll;
        }
    }

    // Lógica quando o vilão morre
    public void VilaoMorreu()
    {
        if (agentvilao != null)
        {
            agentvilao.isStopped = true;
            agentvilao.speed = 0f;
        }

        if (animatorvilao != null)
        {
            animatorvilao.SetBool("caiu", false);
            animatorvilao.SetBool("nocaute", true);
        }
        rb.constraints = RigidbodyConstraints.FreezeAll;
        morreuvilao = true;

        if (!edmundo)
        {
            GameObject somChefeMorreu = GameObject.FindWithTag("somchefemorreu");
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

    public void Resetou()
    {
        if (animatorvilao != null)
        {
            animatorvilao.SetBool("caiu", false);
        }
    }
```
sse script gerencia a vida de um vilão no jogo, incluindo o comportamento ao receber dano e ao morrer. No método Start, são inicializados os componentes necessários, como o Animator, o NavMeshAgent e o Rigidbody, além de definir os valores iniciais de vida e configurar o slider de interface que representa a vida do vilão. O método ReceberDanoVilao reduz a vida do vilão ao receber dano, atualiza a animação de "caiu" e toca um som de dor. Caso o vilão seja o personagem "Edmundo", é instanciado um prefab chamado "GosmaEdmundo" em um ponto específico. Além disso, se a vida do personagem principal (vidaPersonagem) chegar a zero, o movimento do Rigidbody do vilão é completamente travado usando RigidbodyConstraints.FreezeAll. Quando o vilão morre, o método VilaoMorreu para o movimento do NavMeshAgent, ajusta a velocidade para zero e ativa a animação de "nocaute". Novamente, o Rigidbody é travado, e o booleano morreuvilao é definido como verdadeiro. Caso o vilão não seja "Edmundo", um som associado à morte do chefe é tocado, utilizando a tag "somchefemorreu" para encontrar o objeto de som na cena. O método Resetou simplesmente redefine a animação de "caiu" para falso, permitindo que o vilão retome suas animações normais se ainda estiver vivo. Esse script integra ações visuais, sonoras e de lógica, criando uma interação rica ao lidar com o vilão no jogo.

## Vilão Ataca Player
```C#
void Start()
    {
        // Referencia os componentes necessários
        vidaPersonagemScript = player.GetComponent<VidaPersonagem>();
        vidaVilao = GetComponent<VidaVilao>();
        animator = GetComponent<Animator>();
        açõesPersonagem = player.GetComponent<AçõesPersonagem>();

        // Tenta encontrar o script MeloMovimentacao no jogador
        meloMovimentacao = GetComponent<MeloMovimentacao>();
    }

    void Update()
    {
        float distancia = Vector3.Distance(transform.position, player.position);
        if (!vidaPersonagemScript.acabouojogo)
        {
            // Se o script MeloMovimentacao existir, verifica se o jogador está voando
            if (distancia <= distAtaque && (meloMovimentacao == null || meloMovimentacao.voando) && (superSystem == null || !superSystem.isSuperActive))
            {
                animator.SetBool("ataque", true); // Inicia a animação de ataque
                Invoke("NãoPodeAtacar", 1); // Reseta a animação de ataque após 1 segundo
            }
        }
    }

    public void AtacarOJogador()
    {
        // Ataca o jogador se estiver dentro da distância de ataque e se for permitido atacar
        float distancia = Vector3.Distance(transform.position, player.position);
        if (distancia <= distAtaque && (meloMovimentacao == null || meloMovimentacao.voando))
        {
            if (podeatacar)
            {
                podeatacar = false; // Desativa a possibilidade de atacar

                VerificarDesvio(); // Verifica se o jogador desviou do ataque
                Invoke("PodeAtacar", 1); // Permite atacar novamente após 5 segundos
            }
        }
    }

    public void VerificarDesvio()
    {
        // Verifica se o jogador desviou e aplica dano se não tiver desviado
        if (!açõesPersonagem.EstaDesviando())
        {
            vidaPersonagemScript.ReceberDano(1); // Aplica dano ao jogador
        }
        else
        {
            Debug.Log("Jogador desviou do ataque");
        }
    }

    public void NãoPodeAtacar()
    {
        // Reseta a animação de ataque
        animator.SetBool("ataque", false);
    }

    public void PodeAtacar()
    {
        // Permite que o vilão ataque novamente
        podeatacar = true;
    }
```
Esse script gerencia o comportamento de ataque de um inimigo em relação ao jogador, considerando condições como distância, animações e ações específicas do jogador. No método Start, ele referencia componentes essenciais, como os scripts que controlam a vida do jogador (VidaPersonagem), a vida do vilão (VidaVilao), as animações (Animator), as ações do personagem (AçõesPersonagem) e a movimentação do jogador (MeloMovimentacao). Se o script de movimentação for encontrado, ele é usado posteriormente para verificar se o jogador está voando.

No método Update, é constantemente medida a distância entre o inimigo e o jogador. Caso o jogo não tenha terminado (acabouojogo), o inimigo verifica se o jogador está dentro do alcance de ataque e se está voando (caso o script de movimentação exista). Além disso, é considerado se um sistema de "super" (superSystem) está ativo, impedindo ataques durante esse estado. Se as condições forem satisfeitas, a animação de ataque é ativada, e um método é chamado após 1 segundo para desativar a animação.

O método AtacarOJogador realiza o ataque propriamente dito, verificando novamente a distância e se o jogador está voando. Caso o inimigo possa atacar (podeatacar), ele desativa essa possibilidade momentaneamente, chama o método VerificarDesvio para avaliar se o jogador conseguiu desviar do ataque e agende a reabilitação do ataque após 1 segundo.

No método VerificarDesvio, o script verifica, por meio de uma função do script AçõesPersonagem, se o jogador está em estado de desvio. Caso contrário, ele aplica dano ao jogador utilizando o método ReceberDano do script VidaPersonagem. Caso o jogador tenha desviado, um log é exibido para indicar o sucesso no desvio.

Os métodos NãoPodeAtacar e PodeAtacar são responsáveis por resetar o estado de ataque do inimigo. O primeiro desativa a animação de ataque, enquanto o segundo permite que o inimigo ataque novamente ao redefinir a variável podeatacar como verdadeira.

Esse script garante uma interação dinâmica entre inimigo e jogador, considerando aspectos como posicionamento, estados do jogador e cooldowns para os ataques, além de gerenciar animações e ações específicas.

### Chefão fase 1 - Melo Movimentação
```C#
void Start()
    {
        rb = GetComponent<Rigidbody>();
        agent = GetComponent<NavMeshAgent>();
        animator = GetComponent<Animator>();
        vidaVilao = GetComponent<VidaVilao>();

        rb.useGravity = false; // Desativa a gravidade ao começar voando
        agent.enabled = true; // Ativa o NavMeshAgent para começar a seguir o player
        tempoVooRestante = tempoVoando; // Inicializa o tempo de voo restante
        tempoPousoRestante = tempoPousado; // Inicializa o tempo de pouso restante
        StartCoroutine(CicloMosca());
    }

    void Update()
    {
        animator.SetBool("voando", voando);
    }

    IEnumerator CicloMosca()
    {
        while (!vidaVilao.morreuvilao)
        {
            if (voando)
            {
                // A mosca voa até que o tempo de voo restante acabe
                while (tempoVooRestante > 0f)
                {
                    SeguirPlayer();
                    tempoVooRestante -= Time.deltaTime;
                    yield return null;
                }

                if (!pousando) // Verifica se já está pousando
                {
                    yield return StartCoroutine(Pousar()); // Aguarda a conclusão da corrotina
                }
            }
            else if (pousado)
            {
                if (tempoPousoRestante > 0f)
                {
                    tempoPousoRestante -= Time.deltaTime;
                }
                else
                {
                    tempoPousoRestante = tempoPousado; // Reseta o tempo de pouso para o valor inicial
                    yield return StartCoroutine(VoltarAVoarSuave()); // Volta a voar suavemente
                }

                yield return null;
            }
        }
    }

    void SeguirPlayer()
    {
        if (player != null && agent.enabled)
        {
            agent.SetDestination(player.position);

            Vector3 posicaoComAltura = new Vector3(
                transform.position.x,
                alturaVoo,
                transform.position.z
            );
            somVoando.Play();
            transform.position = posicaoComAltura;
        }
    }

    public IEnumerator Pousar()
    {
        somVoando.Stop();
        animator.SetTrigger("cair");
        pousando = true;
        yield return new WaitForSeconds(1f);
        voando = false;
        pousado = true;
        podeReceberDano = true;
        agent.enabled = false;
        rb.useGravity = true;
        rb.velocity = Vector3.zero;
        tempoPousoRestante = tempoPousado;
        pousando = false;
    }

    public void TomarDano()
    {
        // Zera o tempo de pouso, forçando a mosca a voltar a voar imediatamente
        tempoPousoRestante = 0f;
    }

    IEnumerator VoltarAVoarSuave()
    {
        animator.SetTrigger("levantar");

        voando = true;
        pousado = false;
        podeReceberDano = false;
        rb.useGravity = false;
        agent.enabled = true;
        tempoVooRestante = tempoVoando; // Reinicia o tempo de voo

        float alturaInicial = transform.position.y;
        float tempoInicio = Time.time;
        float duracao = 1f;
        jaColidiu = false;

        while (Time.time - tempoInicio < duracao)
        {
            float t = (Time.time - tempoInicio) / duracao;
            Vector3 novaPosicao = new Vector3(
                transform.position.x,
                Mathf.Lerp(alturaInicial, alturaVoo, t),
                transform.position.z
            );
            transform.position = novaPosicao;
            yield return null;
        }

        transform.position = new Vector3(transform.position.x, alturaVoo, transform.position.z);
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Chao") && (pousando || pousado) && !jaColidiu)
        {
            GameObject prefab = Resources.Load<GameObject>("Chao");
            Instantiate(prefab, ponto.position, ponto.rotation);
            queda.Play();
            jaColidiu = true;
        }
    }

```
Este script controla o comportamento de um inimigo voador que alterna entre voar e pousar, com mecânicas detalhadas de movimento, animações e reações a colisões. Na função Start, ele inicializa componentes essenciais como Rigidbody, NavMeshAgent, Animator e o script de vida (VidaVilao). Além disso, desativa a gravidade (indicando que começa no estado de voo), ativa o NavMeshAgent para permitir a navegação, e configura os tempos iniciais de voo e pouso antes de iniciar o ciclo de comportamento (CicloMosca) como uma corrotina.

No método Update, o estado de voo (voando) é refletido na animação associada, mantendo a sincronia entre a lógica do comportamento e as animações.

A corrotina CicloMosca gerencia o ciclo de voo e pouso. Enquanto o vilão não morrer, ela verifica o estado atual da mosca:

Quando está voando, ela segue o jogador (SeguirPlayer) enquanto o tempo de voo restante não acabar. Caso o tempo acabe, a mosca inicia o pouso (Pousar).
Quando está pousada, ela aguarda o tempo de pouso restante acabar. Ao final desse tempo, a mosca volta a voar suavemente (VoltarAVoarSuave).
O método SeguirPlayer faz o inimigo se mover em direção ao jogador utilizando o NavMeshAgent, ajustando sua posição no eixo Y para manter a altura definida para o voo (alturaVoo). O som de voo é reproduzido durante esse movimento.

A corrotina Pousar gerencia o processo de pouso. Ela interrompe o som de voo, ativa a animação de pouso, e após um breve tempo, define o estado do inimigo como pousado. Neste estado, ele pode receber dano, a gravidade é ativada, e o NavMeshAgent é desativado.

O método TomarDano força a mosca a interromper seu pouso e voltar a voar imediatamente, zerando o tempo restante de pouso.

A corrotina VoltarAVoarSuave é responsável por fazer a transição de pouso para voo de forma gradual. Ela ativa as condições de voo (desativa gravidade, habilita o NavMeshAgent) e ajusta suavemente a altura do inimigo até atingir o valor desejado.

No evento de colisão (OnCollisionEnter), se a mosca colidir com o chão durante o pouso ou enquanto está pousada, ela verifica se já colidiu antes (jaColidiu) para evitar repetições. Ao colidir, ela instancia um prefab no ponto de impacto, reproduz o som de queda, e define que a colisão já foi processada.

Esse script combina movimentação dinâmica, animações e interações físicas para criar um comportamento imersivo de um inimigo que alterna entre os estados de voo e pouso, reagindo de forma contextual ao ambiente e às ações do jogador.

### Chefão fase 2 - Zida olha e investe no player
```C#
 void Start()
    {
        // Inicializa a referência ao script de vida do vilão
        vidaVilao = GetComponent<VidaVilao>();
    }

    void Update()
    {
        // Calcula a distância entre o vilão e o jogador
        float distanceToPlayer = Vector3.Distance(transform.position, vilaoSeguePlayer.player.position);

        // Verifica se o jogador está dentro do alcance de detecção, se o vilão não está carregando uma investida e se o vilão ainda tem vida
        if (distanceToPlayer < detectionRange && !vilaoSeguePlayer.isCharging && vidaVilao.Vida > 0)
        {
            Debug.Log("Olhou Investida: " + vilaoSeguePlayer.isCharging); // Exibe no console se o vilão está olhando para o jogador e não está carregando
            // Inicia a investida
            vilaoSeguePlayer.StartCharge();
        }
    }

 private void Start()
    {
        rb = GetComponent<Rigidbody>(); // Obtém o Rigidbody anexado ao vilão
        vidaVilao = GetComponent<VidaVilao>();
        animator = GetComponent<Animator>();
    }

    public void StartCharge()
    {
        if (player != null && rb != null)
        {
            // Define a direção da investida, ignorando o eixo Y para manter a aranha no plano XZ
            Vector3 directionToPlayer = player.position - transform.position;
            directionToPlayer.y = 0; // Mantém o movimento no plano XZ
            direction = directionToPlayer.normalized;
            fumaca.SetActive(true);
            // Aplica a força na direção do alvo
            rb.velocity = direction * chargeForce;
            isCharging = true;
            animator.SetTrigger("investir");
            somInvestida.Play();
            Debug.Log("Investida iniciada. Direção: " + direction + " Força: " + chargeForce);
        }
    }

    private void FixedUpdate()
    {
        if (isCharging)
        {
            // Move o vilão na direção da investida
            rb.velocity = direction * chargeForce;

            // Corrige a rotação para o eixo Z, com ajuste para alinhar a frente da aranha
            Quaternion targetRotation =
                Quaternion.LookRotation(direction) * Quaternion.Euler(0, -90, 0);
            transform.rotation = Quaternion.Slerp(
                transform.rotation,
                targetRotation,
                rotationSpeed * Time.deltaTime
            );
        }

        // Verifica se o vilão venceu
        Vitoria();
    }

    private IEnumerator StopCharge()
    {
        // Congela a posição do Rigidbody, mas não a rotação
        rb.constraints = RigidbodyConstraints.FreezePosition;
        fumaca.SetActive(false);

        // Desabilita as restrições de rotação para permitir a rotação manual
        rb.constraints &= ~RigidbodyConstraints.FreezeRotation;

        animator.SetTrigger("bater");
        Debug.Log("Investida parada.");

        yield return new WaitForSeconds(3);

        float lookDuration = 3f; // Duração de tempo que o vilão deve olhar para o jogador
        float elapsedTime = 0f;

        while (elapsedTime < lookDuration)
        {
            // Atualiza a rotação para olhar continuamente para o jogador
            if (player != null)
            {
                // Calcula a direção do vilão para o jogador
                Vector3 directionToPlayer = player.position - transform.position;
                directionToPlayer.y = 0; // Mantém no plano XZ

                // Cria a rotação de forma suave
                Quaternion targetRotation = Quaternion.LookRotation(directionToPlayer);
                fumacaoreia.SetActive(true);
                // Atualiza a rotação suavemente
                transform.rotation = Quaternion.Slerp(
                    transform.rotation,
                    targetRotation,
                    Time.deltaTime * rotationSpeed
                );
            }

            elapsedTime += Time.deltaTime;
            yield return null; // Espera até o próximo quadro
        }

        // Retoma as restrições de física do Rigidbody
        rb.constraints = RigidbodyConstraints.None;
        rb.constraints = RigidbodyConstraints.FreezeRotation | RigidbodyConstraints.FreezePositionY;

        fumacaoreia.SetActive(false);

        Debug.Log("Investida retomada.");
        rb.WakeUp();
        isCharging = false;
        podeTomarDano = true;
        podeDarDano = true;
    }

    private void OnCollisionEnter(Collision other)
    {
        if (podeTomarDano)
        {
            if (other.gameObject.CompareTag("caixa"))
            {
                TomarDano(other);
            }
            else if (other.gameObject.CompareTag("parede"))
            {
                StartCoroutine(StopCharge());
            }
            else if (
                other.gameObject.CompareTag("Player")
                && !escudoFuncionando.escudoAtivo
                && podeDarDano
            )
            {
                vidaPersonagem.ReceberDano(1); // Aplica dano ao jogador
                podeDarDano = false;
                StartCoroutine(StopCharge());
            }
            else if (other.gameObject.CompareTag("Player") && escudoFuncionando.escudoAtivo)
            {
                StartCoroutine(StopCharge());
                escudoFuncionando.DesativarEscudo();
                GameObject prefab = Resources.Load<GameObject>("escudo");
                Instantiate(prefab, other.contacts[0].point, Quaternion.identity);
            }
        }
    }

    private void TomarDano(Collision other)
    {
        vidaVilao.ReceberDanoVilao(1); // Aplica dano ao vilão
        StartCoroutine(StopCharge());
        Debug.Log("Colidiu com a parede. Investida parada.");
        podeTomarDano = false;

        // Instancia a partícula na posição da parede
        Instantiate(particulaPrefab, other.transform.position, Quaternion.identity);

        // Destroi o objeto com a tag "caixa"
        Destroy(other.gameObject);
        audioSource.Play(); // Toca o som de colisão
        chargeForce += 1;

        Debug.Log("Agora a fforça é: " + chargeDuration);
    }

    private void Vitoria()
    {
        if (vidaVilao.Vida <= 0)
        {
            portalvoltar.SetActive(true); // Ativa o portal de volta
            PlayerPrefs.SetInt("TavernaCompletada", 1); // Marca a fase como completada
        }
    }

```
Esse script controla a lógica de um vilão em um jogo, focando principalmente na realização de uma investida, no dano que ele recebe e em como ele interage com o jogador e outros objetos. Ao começar, o script busca referências importantes, como o Rigidbody para controlar a física do vilão, o Animator para as animações e o script de vida do vilão. No método Update, ele verifica a distância entre o vilão e o jogador. Se o jogador estiver dentro de um alcance definido e o vilão não estiver realizando uma investida, além de ter vida, a investida é iniciada através do método StartCharge. Nesse método, o vilão calcula a direção para o jogador, aplica uma força no Rigidbody para empurrá-lo nessa direção (no plano XZ, sem considerar a altura), ativa a animação de investida e um som associado. Durante a investida, o vilão é movido em direção ao jogador, com sua rotação ajustada para sempre olhar para ele.

Se a investida for interrompida por colisões, como com uma parede, o vilão passa a olhar para o jogador por um tempo determinado. Esse comportamento é controlado no método StopCharge, que congela a física do vilão temporariamente, fazendo com que ele fique parado por alguns segundos. Após esse tempo, o vilão retoma a habilidade de se mover e a investida é finalizada. Caso o vilão colida com objetos como caixas, ele sofre dano e a força da investida aumenta. Se colidir com o jogador e o escudo do jogador não estiver ativo, o vilão causa dano ao jogador. Se o escudo estiver ativo, a investida é interrompida, o escudo é desativado e uma partícula é gerada no ponto de colisão.

Quando a vida do vilão chega a zero, ele ativa um portal para a próxima fase e marca a fase como completada usando o PlayerPrefs. Esse script integra física, animações e interações de combate, gerando uma dinâmica entre o vilão e o jogador no jogo.

### Chefão fase 3 - Edmundo segue e ataca player
```C#
 void Start()
    {
        // Referencia os componentes necessários
        vidaPersonagemScript = player.GetComponent<VidaPersonagem>();
        vidaVilao = GetComponent<VidaVilao>();

        if (vidaPersonagemScript != null)
            vidaPersonagemScript.vidaAtual = 3; // Define a vida inicial do personagem

        navMeshAgent = GetComponent<NavMeshAgent>();

        // Inicia a corrotina para seguir o jogador
        StartCoroutine(ChasePlayer());
    }

    // Corrotina para seguir o jogador e pausar periodicamente
    IEnumerator ChasePlayer()
    {
        while (true)
        {
            if (isChasing)
            {
                navMeshAgent.SetDestination(player.position); // Define o destino do vilão
                yield return new WaitForSeconds(chaseInterval);
                isChasing = false; // Para de perseguir
                navMeshAgent.isStopped = true;
                yield return new WaitForSeconds(stopDuration);
                isChasing = true; // Retoma a perseguição
                navMeshAgent.isStopped = false;
            }
        }
    }

    void Update()
    {
        Seguiranimar(); // Atualiza a animação com base no movimento

        
    }

  

    private void Seguiranimar()
    {
        // Atualiza a animação de andar/parar com base na velocidade do NavMeshAgent
        if (navMeshAgent.velocity != Vector3.zero)
        {
            animator.SetBool("andando", true);
        }
        else
        {
            animator.SetBool("andando", false);
        }
    }
```
Esse script controla o comportamento de um vilão que persegue o jogador utilizando o NavMeshAgent no Unity. Na função Start(), o script inicializa algumas variáveis, como as referências ao script de vida do personagem (vidaPersonagemScript) e do vilão (vidaVilao). Também define a vida inicial do personagem como 3, e começa a corrotina ChasePlayer, que será responsável por fazer o vilão perseguir o jogador de forma intermitente.

Dentro da corrotina ChasePlayer(), o vilão vai para o jogador usando o NavMeshAgent.SetDestination(), ou seja, ele define o destino como a posição do jogador. O vilão persegue o jogador por um intervalo de tempo (chaseInterval), e depois para de perseguir por um tempo (stopDuration). Esse comportamento de parar e retomar a perseguição é controlado pelos valores de isChasing, que alternam entre true (perseguindo) e false (parado), além de controlar se o NavMeshAgent está ativo ou parado com a propriedade navMeshAgent.isStopped.

No método Update(), o script chama a função Seguiranimar(), que é responsável por atualizar a animação do vilão com base na sua velocidade. Se a velocidade do NavMeshAgent for diferente de zero, ou seja, se o vilão estiver se movendo, a animação de andar (andando) é ativada. Caso contrário, a animação de andar é desativada, e o vilão "para" visualmente.

Esse script é útil para dar um comportamento dinâmico ao vilão, permitindo que ele persiga o jogador de forma intermitente, ao mesmo tempo em que altera a animação com base no movimento.

### Chefona fase 4 - Olívia lança e se movimenta
```C#
void Start()
    {
        animator = GetComponent<Animator>();
        rb = GetComponent<Rigidbody>();
    }

    private IEnumerator MoverEntreWaypoints()
    {
        while (!vidaVilao.morreuvilao) // Continua enquanto o vilão não estiver morto
        {
            if (waypoints.Count == 0)
                yield break;

            int randomIndex;
            do
            {
                randomIndex = Random.Range(0, waypoints.Count);
            } while (randomIndex == waypointAtual);

            waypointAtual = randomIndex;
            Transform targetWaypoint = waypoints[randomIndex];

            andando = true; // Define como andando ao começar a mover
            animator.SetBool("andando", true); // Atualiza o Animator

            while (
                Vector3.Distance(
                    new Vector3(transform.position.x, 0, transform.position.z),
                    new Vector3(targetWaypoint.position.x, 0, targetWaypoint.position.z)
                ) > 0.1f
            )
            {
                Vector3 direcao = new Vector3(
                    targetWaypoint.position.x - transform.position.x,
                    0, // Ignora a altura
                    targetWaypoint.position.z - transform.position.z
                ).normalized;

                transform.position += direcao * moveSpeed * Time.deltaTime;

                Quaternion lookRotation = Quaternion.LookRotation(direcao);
                lookRotation.x = 0;
                lookRotation.z = 0;
                transform.rotation = Quaternion.Slerp(
                    transform.rotation,
                    lookRotation,
                    Time.deltaTime * rotationSpeed
                );

                yield return null;
            }

            andando = false; // Define como parado ao atingir o destino
            animator.SetBool("andando", false); // Atualiza o Animator

            if (podeLancar)
            {
                yield return StartCoroutine(LançarCaixaPeriodicamente());
            }

            yield return new WaitForSeconds(5f);
        }
    }

    private IEnumerator LançarCaixaPeriodicamente()
    {
        if (caixa == null)
        {
            animator.SetTrigger("lançar");
            yield return StartCoroutine(RotacionarDuranteAnimacao());
        }
    }

    private IEnumerator RotacionarDuranteAnimacao()
    {
        float tempoAnimacao = animator.GetCurrentAnimatorStateInfo(0).length;
        float tempoDecorrido = 0f;

        while (tempoDecorrido < tempoAnimacao)
        {
            RotacionarParaJogador();
            tempoDecorrido += Time.deltaTime;
            yield return null;
        }
    }

    private void RotacionarParaJogador()
    {
        if (player != null)
        {
            Vector3 direcao = (player.position - transform.position).normalized;
            Quaternion lookRotation = Quaternion.LookRotation(direcao);
            lookRotation.x = 0;
            lookRotation.z = 0;
            transform.rotation = Quaternion.Slerp(
                transform.rotation,
                lookRotation,
                Time.deltaTime * rotationSpeed
            );
        }
    }

    public void LançarCaixa()
    {
        caixa = Instantiate(caixaPrefab, spawnPoint.position, spawnPoint.rotation);
        Rigidbody rb = caixa.GetComponent<Rigidbody>();
        Vector3 direcaoLançamento = (player.position - spawnPoint.position).normalized;
        rb.AddForce(direcaoLançamento * throwForce, ForceMode.Impulse);
        caixa.AddComponent<CaixaDanoNoPlayer>();
        caixa = null;
    }

    public void AtivarMovimentoEAção()
    {
        podeLancar = true;  // Permite lançar caixas
        StartCoroutine(MoverEntreWaypoints());  // Inicia o movimento entre os waypoints
    }

```
Este script controla o comportamento de um vilão que se move entre waypoints e pode lançar caixas periodicamente para o jogador. O vilão também gira em direção ao jogador enquanto realiza essas ações.

Na função Start(), o script obtém as referências para o Animator e Rigidbody, essenciais para controlar as animações de movimento e a física do vilão.

A corrotina MoverEntreWaypoints() faz o vilão se mover aleatoriamente entre pontos de forma contínua, desde que ele não esteja morto (indicado por vidaVilao.morreuvilao). A cada iteração, o vilão escolhe um waypoint aleatório (mas diferente do anterior), e se move até esse ponto. Durante esse movimento, ele ajusta sua rotação para sempre olhar na direção do próximo ponto e ativa a animação de "andar". Quando o vilão chega ao waypoint, a animação de andar é desativada, e ele aguarda um intervalo de 5 segundos antes de continuar.

Caso o vilão tenha a permissão de lançar caixas (podeLancar), ele entra na corrotina LançarCaixaPeriodicamente(), que verifica se o vilão pode lançar uma caixa. Caso possa, o vilão executa a animação de "lançar" e, durante a animação, continua a girar em direção ao jogador através da corrotina RotacionarDuranteAnimacao(). Essa rotação é feita suavemente utilizando Quaternion.Slerp().

A função LançarCaixa() é responsável por instanciar a caixa, aplicando uma força nela para lançar na direção do jogador. A caixa é instanciada no ponto de spawn, e após ser lançada, é descartada (caixa = null).

O método AtivarMovimentoEAção() ativa a capacidade do vilão de lançar caixas e inicia a movimentação entre os waypoints, permitindo que o vilão execute essas ações em sequência.

O comportamento global é focado em movimentação entre waypoints de forma aleatória, interação com o jogador ao lançar caixas, e rotação contínua para manter o vilão sempre virado para o jogador.

### Caixa dano no Player

```C#
void Start()
    {
        player = GameObject.FindGameObjectWithTag("Player");
        vidaPersonagem = player.GetComponent<VidaPersonagem>();
    }

    private void OnCollisionEnter(Collision other)
    {
        // Se a colisão for com o jogador e ainda não tiver colidido antes
        if (other.gameObject.CompareTag("Player") && !jaColidiu)
        {
            vidaPersonagem.ReceberDano(1);
            jaColidiu = true;
            GameObject prefab = Resources.Load<GameObject>("Bombadedinehirobow");
            Instantiate(prefab, other.transform.position, Quaternion.identity);
            Destroy(gameObject);

            // Para a caixa ao colidir com o jogador
        }
        if (other.gameObject.CompareTag("outroobj") || other.gameObject.CompareTag("bomba"))
        {
            
            jaColidiu = true;
        }
    }
```
O script começa no método Start(), onde ele encontra o jogador no cenário utilizando a tag "Player" e obtém uma referência ao componente VidaPersonagem do jogador. Isso permite que o script altere a vida do jogador quando ocorre uma colisão.

No método OnCollisionEnter(Collision other), que é chamado sempre que o objeto com esse script colide com outro, ele verifica o tipo de colisão. Se o objeto colidido for o jogador, e a colisão ainda não tiver ocorrido (verificado pela variável jaColidiu), o script chama o método ReceberDano(1) no script de vida do jogador, reduzindo a vida do jogador em 1. Após isso, a variável jaColidiu é definida como true, garantindo que o evento de colisão não seja executado novamente. Em seguida, o script carrega um prefab chamado "Bombadedinehirobow" da pasta Resources e o instancia na posição do jogador, provavelmente representando uma explosão ou efeito visual. Após a criação do prefab, o objeto que colidiu é destruído.

Se o objeto colidido for um outro tipo de objeto, com a tag "outroobj" ou "bomba", o código simplesmente define jaColidiu como true, evitando que a colisão seja processada novamente, mas sem realizar nenhuma outra ação. Isso impede que a lógica de dano ou efeito seja aplicada mais de uma vez na mesma colisão.

Esse script, portanto, gerencia colisões com o jogador, causando dano e gerando efeitos visuais, além de garantir que a colisão só seja tratada uma vez. Ele também lida com colisões com outros objetos, mas sem realizar ações adicionais, apenas registrando que a colisão aconteceu.

