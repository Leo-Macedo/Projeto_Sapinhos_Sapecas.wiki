Scripts Essenciais  da Fase 1
# PASSAR FASES
```C#
void Start()
    {
        allAgents = Object.FindObjectsByType<NavMeshAgent>(FindObjectsSortMode.None);

        foreach (NavMeshAgent agent in allAgents)
        {
            agent.enabled = false;
        }
        animMensagem7 = mensagem7.GetComponent<Animator>();
        animMensagem8 = mensagem8.GetComponent<Animator>();
        animMensagem9 = mensagem9.GetComponent<Animator>();
        animMensagem10 = mensagem10.GetComponent<Animator>();

        player = GetComponent<Transform>();
        vidaPersonagem = GetComponent<VidaPersonagem>();
        AtivarCapangas("CapangaAndar2", 2); // Ativar capangas do andar 2
    }

    void Update()
    {
        if (boolandar2)
        {
            VerificarCapangasMortos(2);
        }
        else if (boolandar3)
        {
            VerificarCapangasMortos(3);
        }
        else if (boolandar4)
        {
            VerificarCapangasMortos(4);
        }
    }

    // Função que será chamada quando o jogador chegar no próximo andar
    public void AtivarCapangas(string nomeCapanga, int andar)
    {
        List<GameObject> capangasLista = GetCapangasListaPorAndar(andar);
        capangasLista.Clear();

        // Encontra todos os capangas pelo nome específico e adiciona à lista correspondente
        GameObject[] capangasArray = GameObject.FindGameObjectsWithTag("capanga");
        foreach (GameObject capanga in capangasArray)
        {
            if (capanga.activeInHierarchy && capanga.name.Contains(nomeCapanga)) // Verifica se o nome contém o identificador do andar
            {
                capangasLista.Add(capanga); // Adiciona apenas capangas ativos à lista
                Debug.Log($"Capanga {capanga.name} adicionado à lista do andar {andar}.");
            }
        }

        Debug.Log($"Total de capangas no andar {andar}: {capangasLista.Count}");
    }

    private List<GameObject> GetCapangasListaPorAndar(int andar)
    {
        switch (andar)
        {
            case 2:
                return capangasAndar2;
            case 3:
                return capangasAndar3;
            case 4:
                return capangasAndar4;
            default:
                return new List<GameObject>();
        }
    }

    // Verifica se todos os capangas do andar atual estão mortos
    private void VerificarCapangasMortos(int andar)
    {
        List<GameObject> capangasLista = GetCapangasListaPorAndar(andar);

        // Cria uma lista temporária para armazenar capangas que devem ser removidos
        List<GameObject> capangasParaRemover = new List<GameObject>();

        // Verifica todos os capangas na lista
        foreach (GameObject capanga in capangasLista)
        {
            // Pega o script CapangaSegueEMorre de cada capanga
            CapangaSegueEMorre capangaScript = capanga.GetComponent<CapangaSegueEMorre>();

            // Se o capanga estiver morto, adiciona ele à lista de remoção
            if (capangaScript != null && capangaScript.morreu)
            {
                capangasParaRemover.Add(capanga);
            }
        }

        // Remove todos os capangas mortos da lista original
        foreach (GameObject capanga in capangasParaRemover)
        {
            capangasLista.Remove(capanga);
            Debug.Log($"Capanga {capanga.name} removido da lista do andar {andar}.");
        }

        // Verifica se não há mais capangas
        if (capangasLista.Count == 0)
        {
            if (andar == 3 && !tocouCutScene3)
            {
                StartCoroutine(AcaoQuandoCapangasAndar3Morreram());
            }
            else if (andar == 4 && !tocouCutScene4)
            {
                StartCoroutine(AcaoQuandoCapangasAndar4Morreram());
            }
            else
            {
                AcaoQuandoSemCapangas();
            }
        }
    }

    // Função que será chamada quando todos os capangas estiverem mortos
    void AcaoQuandoSemCapangas()
    {
        foreach (NavMeshAgent agent in allAgents)
        {
            if (agent != null && agent.gameObject != null) // Verifica se o agente ainda existe
            {
                agent.enabled = false;
            }
        }

        animatorEscada.SetTrigger("desceu");
        Debug.Log("Todos os capangas estão mortos!");
    }

    public IEnumerator AcaoQuandoCapangasAndar3Morreram()
    {
        Debug.Log("Todos os capangas estão mortos do andar 3!");
        superRonaldinho.podeUtar = false;

        cutsceneSubiuParkour1.Play();
        tocouCutScene3 = true;
        vidaPlayer.SetActive(false);
        Super.SetActive(false);
        somNoti.Play();
        mensagem7.SetActive(true);
        yield return new WaitForSeconds(5);
        animMensagem7.SetTrigger("fechou");
    }

    public IEnumerator AcaoQuandoCapangasAndar4Morreram()
    {
        Debug.Log("Todos os capangas estão mortos do andar 4!");
        superRonaldinho.podeUtar = false;

        cutsceneSubiuParkour2.Play();
        tocouCutScene4 = true;
        vidaPlayer.SetActive(false);
        Super.SetActive(false);
        somNoti.Play();
        mensagem10.SetActive(true);
        yield return new WaitForSeconds(5);
        animMensagem10.SetTrigger("fechou");
    }

    public IEnumerator DesativarParkour1()
    {
        cutsceneDesceuParkour1.Play();
        superRonaldinho.podeUtar = true;

        yield return new WaitForSeconds((float)cutsceneDesceuParkour1.duration);
        boolandar4 = true;
        boolandar3 = false;
        vidaPersonagem.vidaAtual = 3;
        vidaPlayer.SetActive(true);
        Super.SetActive(true);
        AtivarCapangas("CapangaAndar4", 4); // Ativar capangas do andar 4
        somNoti.Play();
        mensagem8.SetActive(true);
        yield return new WaitForSeconds(5);
        animMensagem8.SetTrigger("fechou");
        somNoti.Play();
        mensagem9.SetActive(true);
        yield return new WaitForSeconds(5);
        animMensagem9.SetTrigger("fechou");
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("andar2"))
        {
            player.position = andar2.position;
            player.rotation = Quaternion.Euler(0, andar2.rotation.eulerAngles.y, 0); // Define apenas a rotação no eixo Y

            StartCoroutine(verificarFasePredio.Andar2());
            verificarFasePredio.AtualizarControladorFases();
        }
        if (other.gameObject.CompareTag("andar3"))
        {
            player.position = andar3.position;
            player.rotation = Quaternion.Euler(0, andar3.rotation.eulerAngles.y, 0); // Define apenas a rotação no eixo Y

            StartCoroutine(verificarFasePredio.Andar3());
            verificarFasePredio.AtualizarControladorFases();
        }
        if (other.gameObject.CompareTag("falsoandar4"))
        {
            StartCoroutine(DesativarParkour1());
        }

        if (other.gameObject.CompareTag("andar4"))
        {
            player.position = andar4.position;
            player.rotation = Quaternion.Euler(0, andar4.rotation.eulerAngles.y, 0); // Define apenas a rotação no eixo Y

            StartCoroutine(verificarFasePredio.Andar4());
            verificarFasePredio.AtualizarControladorFases();
        }
    }
```
O código implementa a lógica de progressão por fases em um jogo, gerenciando inimigos (capangas) em diferentes andares de um prédio e reagindo à interação do jogador. Na inicialização, ele desativa todos os agentes de movimentação (NavMeshAgents), configura os animadores de mensagens e ativa os capangas do segundo andar, filtrando-os por nome e adicionando-os a uma lista específica. Durante o jogo, a cada quadro, o código verifica se os capangas de um andar específico foram derrotados, removendo os que morreram e desencadeando ações caso todos os inimigos tenham sido eliminados. Para cada andar, há uma lista correspondente de capangas, gerenciada dinamicamente.

Quando todos os capangas de um andar são derrotados, ações específicas são executadas. Se for o andar 3 ou 4, uma cutscene é reproduzida, e mensagens temporárias são exibidas na tela. Em geral, quando não há mais capangas, todos os agentes são desativados, e uma animação de descida de escada é ativada. O sistema também gerencia a progressão do jogador por andares, detectando colisões com áreas específicas do mapa. Ao entrar em um novo andar, o jogador é posicionado corretamente, e uma validação da fase é acionada. Além disso, há lógica para transição entre andares especiais, como o uso de parkour, que ativa novos desafios e reconfigura as condições do jogo.

A implementação utiliza listas para gerenciar os capangas de cada andar, corrotinas para ações temporizadas, como animações e mensagens, e condicionais para controlar a progressão da fase. Com isso, o código organiza a sequência de eventos e permite ao jogador avançar pelos andares enquanto enfrenta os desafios.

# MATAR MELO
```C#
void Start()
    {
        vidaVilao = melo.GetComponent<VidaVilao>();
        meloMovimentacao = melo.GetComponent<MeloMovimentacao>();
        rbJogador = GetComponent<Rigidbody>(); // Obtém o Rigidbody do jogador
    }

    void LateUpdate()
    {
        if (vidaVilao.Vida <= 0)
        {
            Vitoria();
        }
    }

    void OnCollisionEnter(Collision other)
    {
        if (other.gameObject.CompareTag("melo"))
        {
            Debug.Log("colidiu com melo");
            if (vidaVilao != null && meloMovimentacao.podeReceberDano)
            {
                float alturaJogador = transform.position.y;
                float alturaMelo = melo.transform.position.y;
                Debug.Log($"Altura do jogador: {alturaJogador}, Altura do melo: {alturaMelo}");

                if (alturaJogador > alturaMelo + alturaColisaoCabeça && podeatacar)
                {
                    vidaVilao.ReceberDanoVilao(1);
                    Instantiate(efeitoDanoPrefab, other.contacts[0].point, Quaternion.identity);

                    // Calcula a direção de recuo para trás
                    Vector3 direcaoRecuo = (transform.position - melo.transform.position).normalized;
                    direcaoRecuo.y = 0; // Mantém a força apenas no plano horizontal
                    rbJogador.AddForce(direcaoRecuo * forcaRecuo, ForceMode.Impulse);

                    podeatacar = false;
                    Invoke("ResetaPodeAtacar", 2f);
                    meloMovimentacao.TomarDano();
                }
            }
        }
    }

    public void ResetaPodeAtacar()
    {
        podeatacar = true;
    }

    public void Vitoria()
    {
        portal.SetActive(true);
        PlayerPrefs.SetInt("PredioCompletado", 1);
    }
}

3. SAPULAO
  void Start()
    {
        rb = ronaldinho.GetComponent<Rigidbody>();
        transformRonaldinho = ronaldinho.GetComponent<Transform>();
        corInicial = slider.color; // Guarda a cor inicial do slider

        StartChargingSuper();

        // Inicializa o slider
        superSlider.maxValue = chargeTime;
        superSlider.value = 0f;
    }

    void Update()
    {
        CarregarSuper();
    }

    private void CarregarSuper()
    {
        if (isCharging)
        {
            currentChargeTime += Time.deltaTime;
            superSlider.value = currentChargeTime;

            if (currentChargeTime >= chargeTime)
            {
                isCharging = false;
                isSuperReady = true;
                slider.color = corSuper;
                superSlider.transform.localScale += new Vector3(0.2f, 0.2f, 0.2f);
                Debug.Log("Super carregado e pronto para ativar!");
            }
        }

        if (isSuperReady && Input.GetKeyDown(KeyCode.R) && podeUtar)
        {
            ActivateSuper();
        }

        if (isSuperActive)
        {
            currentChargeTime = 0f;
            superSlider.value = 0f;

            Invoke("DeactivateSuper", 3);
        }
    }

    public void StartChargingSuper()
    {
        isCharging = true;
        currentChargeTime = 0f;
        superSlider.value = currentChargeTime;
        isSuperReady = false;
        isSuperActive = false;
        slider.color = corInicial;
    }

    private void ActivateSuper()
    {
        if (isSuperReady)
        {
            Debug.Log("Super ativado!");
            sapulaoPulo.Play();
            slider.color = corInicial;
            superSlider.transform.localScale -= new Vector3(0.2f, 0.2f, 0.2f);

            isSuperActive = true;
            isSuperReady = false;

            Physics.IgnoreLayerCollision(camadaRonaldinho, camadaCapangas, true);

            Pular(multiplicadorSuper);

            GameObject prefab = Resources.Load<GameObject>("Sapulao2");
            Instantiate(prefab, ponto2.position, ponto2.rotation);

        }
    }

    private void DeactivateSuper()
    {
        Debug.Log("Super desativado!");
        isSuperActive = false;

        Physics.IgnoreLayerCollision(camadaRonaldinho, camadaCapangas, false);

        StartChargingSuper();
    }

    private void Pular(float multiplicador = 1f)
    {
        rb.AddForce(Vector3.up * 10f * multiplicador, ForceMode.Impulse);
        Debug.Log("Pulo ativado com multiplicador: " + multiplicador);
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Chao") && isSuperActive)
        {
            StartCoroutine(AplicarForcaCapangas());
        }
    }

    private IEnumerator AplicarForcaCapangas()
    {
        GameObject prefab = Resources.Load<GameObject>("Chao");
        Instantiate(prefab, ponto.position, ponto.rotation);
        sapulaoQueda.Play();
        yield return new WaitForSeconds(0.1f);

        Collider[] capangas = Physics.OverlapSphere(
            transformRonaldinho.position,
            raioDetectarCapangas
        );
        foreach (var col in capangas)
        {
            if (col.CompareTag("capanga"))
            {
                NavMeshAgent agent = col.GetComponent<NavMeshAgent>();
                Rigidbody capangaRb = col.GetComponent<Rigidbody>();
                CapangaSegueEMorre capangaSegueEMorre = col.GetComponent<CapangaSegueEMorre>();

                if (agent != null)
                {
                    agent.enabled = false; // Desativa temporariamente o NavMeshAgent
                }

                if (capangaRb != null)
                {
                    Vector3 direcaoParaTras = (
                        col.transform.position - transformRonaldinho.position
                    ).normalized;
                    Vector3 forcaTotal = (direcaoParaTras * forcaTras) + (Vector3.up * forcaCima);

                    capangaRb.AddForce(forcaTotal, ForceMode.Impulse);
                    capangaSegueEMorre.GetComponent<CapangaSegueEMorre>().ReceberDanoCapanga(2);
                    Debug.Log("Capanga empurrado para trás e para cima com força diagonal!");
                }

                if (agent != null)
                {
                    StartCoroutine(ReativarNavMeshAgent(agent));
                }
            }
        }
    }

    private IEnumerator ReativarNavMeshAgent(NavMeshAgent agent)
    {
        yield return new WaitForSeconds(3f); // Tempo para reativar o NavMeshAgent após o super
        agent.enabled = true;
    }
```
 Esse código faz parte de um script que gerencia a interação entre o jogador e um vilão chamado "melo" em um jogo. Ele lida com a colisão entre o jogador e o vilão, aplica lógica de dano e gerencia a vitória do jogador. No início do jogo, na função Start, o script obtém referências aos componentes necessários, como a saúde do vilão (VidaVilao), o script de movimentação do vilão (MeloMovimentacao) e o Rigidbody do jogador para aplicar forças físicas.

Na função LateUpdate, que é chamada após Update, o código verifica se a vida do vilão chegou a zero. Se isso for verdade, a função Vitoria() é chamada, indicando que o jogador venceu a fase.

A função OnCollisionEnter é acionada quando o jogador colide com um objeto. Se o objeto colidido tiver a tag "melo" (o vilão), o código executa a lógica de colisão. Primeiro, ele imprime mensagens de depuração indicando a colisão e as alturas do jogador e do vilão para verificar a condição de ataque. Se a altura do jogador for maior do que a do vilão, somada a um valor de colisão (alturaColisaoCabeça), e o jogador estiver autorizado a atacar (podeatacar for verdadeiro), o vilão recebe dano (usando a função ReceberDanoVilao), e um efeito de dano é instanciado na posição de contato da colisão.

A força de recuo é calculada com base na direção do jogador em relação ao vilão, mas mantendo a força apenas no plano horizontal (com a componente y zerada). Essa força é aplicada ao jogador usando AddForce com o modo Impulse, o que cria um efeito de recuo instantâneo. A variável podeatacar é então definida como falsa e um método ResetaPodeAtacar é chamado após 2 segundos usando Invoke, permitindo que o jogador ataque novamente após esse período. Além disso, o vilão chama a função TomarDano de seu script de movimentação.

Por fim, a função Vitoria() é usada para definir o portal como ativo, permitindo a transição para a próxima fase, e salva um valor em PlayerPrefs indicando que o prédio foi completado, o que pode ser usado para gerenciar o progresso do jogador no jogo.

# SAPULÃO

```C#
 void Start()
    {
        rb = ronaldinho.GetComponent<Rigidbody>();
        transformRonaldinho = ronaldinho.GetComponent<Transform>();
        corInicial = slider.color; // Guarda a cor inicial do slider

        StartChargingSuper();

        // Inicializa o slider
        superSlider.maxValue = chargeTime;
        superSlider.value = 0f;
    }

    void Update()
    {
        CarregarSuper();
    }

    private void CarregarSuper()
    {
        if (isCharging)
        {
            currentChargeTime += Time.deltaTime;
            superSlider.value = currentChargeTime;

            if (currentChargeTime >= chargeTime)
            {
                isCharging = false;
                isSuperReady = true;
                slider.color = corSuper;
                superSlider.transform.localScale += new Vector3(0.2f, 0.2f, 0.2f);
                Debug.Log("Super carregado e pronto para ativar!");
            }
        }

        if (isSuperReady && Input.GetKeyDown(KeyCode.R) && podeUtar)
        {
            ActivateSuper();
        }

        if (isSuperActive)
        {
            currentChargeTime = 0f;
            superSlider.value = 0f;

            Invoke("DeactivateSuper", 3);
        }
    }

    public void StartChargingSuper()
    {
        isCharging = true;
        currentChargeTime = 0f;
        superSlider.value = currentChargeTime;
        isSuperReady = false;
        isSuperActive = false;
        slider.color = corInicial;
    }

    private void ActivateSuper()
    {
        if (isSuperReady)
        {
            Debug.Log("Super ativado!");
            sapulaoPulo.Play();
            slider.color = corInicial;
            superSlider.transform.localScale -= new Vector3(0.2f, 0.2f, 0.2f);

            isSuperActive = true;
            isSuperReady = false;

            Physics.IgnoreLayerCollision(camadaRonaldinho, camadaCapangas, true);

            Pular(multiplicadorSuper);

            GameObject prefab = Resources.Load<GameObject>("Sapulao2");
            Instantiate(prefab, ponto2.position, ponto2.rotation);

        }
    }

    private void DeactivateSuper()
    {
        Debug.Log("Super desativado!");
        isSuperActive = false;

        Physics.IgnoreLayerCollision(camadaRonaldinho, camadaCapangas, false);

        StartChargingSuper();
    }

    private void Pular(float multiplicador = 1f)
    {
        rb.AddForce(Vector3.up * 10f * multiplicador, ForceMode.Impulse);
        Debug.Log("Pulo ativado com multiplicador: " + multiplicador);
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Chao") && isSuperActive)
        {
            StartCoroutine(AplicarForcaCapangas());
        }
    }

    private IEnumerator AplicarForcaCapangas()
    {
        GameObject prefab = Resources.Load<GameObject>("Chao");
        Instantiate(prefab, ponto.position, ponto.rotation);
        sapulaoQueda.Play();
        yield return new WaitForSeconds(0.1f);

        Collider[] capangas = Physics.OverlapSphere(
            transformRonaldinho.position,
            raioDetectarCapangas
        );
        foreach (var col in capangas)
        {
            if (col.CompareTag("capanga"))
            {
                NavMeshAgent agent = col.GetComponent<NavMeshAgent>();
                Rigidbody capangaRb = col.GetComponent<Rigidbody>();
                CapangaSegueEMorre capangaSegueEMorre = col.GetComponent<CapangaSegueEMorre>();

                if (agent != null)
                {
                    agent.enabled = false; // Desativa temporariamente o NavMeshAgent
                }

                if (capangaRb != null)
                {
                    Vector3 direcaoParaTras = (
                        col.transform.position - transformRonaldinho.position
                    ).normalized;
                    Vector3 forcaTotal = (direcaoParaTras * forcaTras) + (Vector3.up * forcaCima);

                    capangaRb.AddForce(forcaTotal, ForceMode.Impulse);
                    capangaSegueEMorre.GetComponent<CapangaSegueEMorre>().ReceberDanoCapanga(2);
                    Debug.Log("Capanga empurrado para trás e para cima com força diagonal!");
                }

                if (agent != null)
                {
                    StartCoroutine(ReativarNavMeshAgent(agent));
                }
            }
        }
    }

    private IEnumerator ReativarNavMeshAgent(NavMeshAgent agent)
    {
        yield return new WaitForSeconds(3f); // Tempo para reativar o NavMeshAgent após o super
        agent.enabled = true;
    }
```
Esse código gerencia a ativação de uma habilidade especial ("super") de um personagem chamado Ronaldinho em um jogo. Ele usa componentes de Unity, como Rigidbody, Transform, Collider, e NavMeshAgent, além de manipular elementos de UI como sliders para indicar o progresso de carregamento da habilidade.

Na função Start, o script inicializa as variáveis de estado, obtém referências aos componentes necessários do personagem (Rigidbody e Transform), e configura o slider que representa o carregamento da habilidade especial. O carregamento é iniciado chamando StartChargingSuper, que prepara a habilidade para ser carregada. O slider é configurado para ter um valor máximo igual ao tempo de carga (chargeTime).

A função Update é chamada a cada quadro e gerencia o carregamento e ativação da habilidade. Se isCharging for verdadeiro, o tempo de carga (currentChargeTime) é incrementado com o tempo que passa desde o último quadro. Quando a carga atinge ou ultrapassa chargeTime, a habilidade é considerada pronta, e isSuperReady é definido como verdadeiro, alterando a cor do slider e aumentando seu tamanho para indicar que a habilidade está disponível.

Se isSuperReady for verdadeiro e o jogador pressionar a tecla R enquanto podeUtar for verdadeiro, a função ActivateSuper é chamada. Isso desativa o agente de navegação dos inimigos (capangas), aplica uma força de pulo ao jogador com um multiplicador de força, e instância um prefab de efeito visual em um ponto específico. A habilidade fica ativa por 3 segundos, e o método DeactivateSuper é chamado após esse tempo para reverter as mudanças, como reativar a colisão com os capangas e reiniciar o carregamento da habilidade.

Na função OnCollisionEnter, se o jogador colidir com o chão enquanto a habilidade estiver ativa, o método AplicarForcaCapangas é chamado. Esse método instancia um prefab de efeito no chão e aplica uma força para trás e para cima nos capangas ao redor do jogador. Ele usa Physics.OverlapSphere para detectar os capangas em um raio de detecção e aplica a força em cada um, desativando temporariamente seu NavMeshAgent e aplicando dano usando o método ReceberDanoCapanga. Após 3 segundos, o agente de navegação é reativado através de uma corrotina ReativarNavMeshAgent.

O método Pular é responsável por aplicar uma força de pulo ao jogador, usando o componente Rigidbody. Já o método StartChargingSuper reseta as variáveis de estado para começar o carregamento da habilidade novamente, e o método DeactivateSuper desativa a habilidade, revertendo as alterações feitas durante a ativação.

Em resumo, esse script gerencia o carregamento, ativação e efeito de uma habilidade especial de um personagem, aplicando dano aos inimigos ao seu redor e controlando o estado de suas habilidades e efeitos visuais no jogo.
