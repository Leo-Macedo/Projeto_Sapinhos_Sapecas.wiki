Scripts Essenciais da Fase 3 
# PASSAR LABIRINTO
```C#
void Start()
    {
        player = GetComponent<Transform>();
        movimento2 = GetComponent<Movimento2>();
        veloAndandoInicial = movimento2.veloAndando;
        veloCorrendoInicial = movimento2.veloCorrendo;
        StartCoroutine(ControlarMovimentoDuranteCutscene());
    }

    void Update() { }

    private void OnCollisionEnter(Collision other)
    {
        if (other.gameObject.CompareTag("certo") && !flag)
        {
            contador++;
            Debug.Log("Caminho certo: 0" + contador);

            VerificarLabirinto();
            flag = true;
        }
        if (other.gameObject.CompareTag("errado") && !flag)
        {
            contador = 0;
            Debug.Log("Caminho errado: " + contador);

            VerificarLabirinto();
            flag = true;
        }
    }

    private void VerificarLabirinto()
    {
        switch (contador)
        {
            case 0:
                StartCoroutine(TP(0));
                break;

            case 1:
                StartCoroutine(TP(1));
                break;

            case 2:
                StartCoroutine(TP(2));
                break;

            case 3:
                StartCoroutine(TP(3));
                break;

            case 4:
                StartCoroutine(TP(4));
                break;
            case 5:
                StartCoroutine(TrocarCena());
                break;
        }
    }

    public IEnumerator TP(int num)
    {
        if (animatorFade != null)
        {
            animatorFade.SetTrigger("fechar");
        }
        yield return new WaitForSeconds(2);
        player.position = waypoints[num].position;
        player.rotation = Quaternion.Euler(0, waypoints[num].rotation.eulerAngles.y, 0); // Define apenas a rotação no eixo Y
        yield return new WaitForSeconds(0.1f);
        if (animatorFade != null)
        {
            animatorFade.SetTrigger("abrir");
        }

        flag = false;
        yield return new WaitForSeconds(0.5f);
        if (num == 0)
        {
            txtErrado.SetActive(true);
            som[1].Play();
        }
        else
        {
            txtCorreto.SetActive(true);
            som[0].Play();
        }

        yield return new WaitForSeconds(3f);

        txtErrado.SetActive(false);
        txtCorreto.SetActive(false);
    }

    public IEnumerator TrocarCena()
    {
        if (animatorFade != null)
        {
            animatorFade.SetTrigger("fechar");
        }

        yield return new WaitForSeconds(2);
        SceneManager.LoadScene("Cassino");
    }

    private IEnumerator ControlarMovimentoDuranteCutscene()
    {
        // Zera a velocidade
        movimento2.veloAndando = 0f;
        movimento2.veloCorrendo = 0f;
        yield return new WaitForSeconds(0.5f);

        // Espera pela duração da cutscene
        yield return new WaitForSeconds((float)cutscene.duration);

        // Restaura as velocidades iniciais
        movimento2.veloAndando = veloAndandoInicial;
        movimento2.veloCorrendo = veloCorrendoInicial;
        somNoti.Play();
        mensagem[0].SetActive(true);
        yield return new WaitForSeconds(5);
        animatorMSG[0].SetTrigger("fechou");
        somNoti.Play();
        mensagem[1].SetActive(true);
        yield return new WaitForSeconds(5);
        animatorMSG[1].SetTrigger("fechou");
    }
```
Este script, usado em Unity, gerencia a navegação do jogador em um labirinto e a troca de cenas, além de controlar o movimento do jogador durante uma cutscene. No método Start(), as variáveis e componentes necessários, como o player e o componente Movimento2, são inicializados, e as velocidades iniciais de caminhada e corrida são armazenadas. A função também inicia uma coroutine chamada ControlarMovimentoDuranteCutscene(). O método Update() está vazio, indicando que não há atualizações em tempo real a cada frame. A função OnCollisionEnter(Collision other) detecta colisões com objetos no jogo. Se o jogador colidir com um objeto com a tag "certo" e flag for false, o contador é incrementado e uma mensagem de caminho certo é exibida no console. Se a colisão for com um objeto com a tag "errado", o contador é zerado e uma mensagem de caminho errado é exibida. Em ambos os casos, a função VerificarLabirinto() é chamada e flag é definido como true para evitar múltiplas ativações. A função VerificarLabirinto() chama uma coroutine TP() para teleportar o jogador para um ponto específico do labirinto de acordo com o valor do contador, e quando o contador chega a 5, a coroutine TrocarCena() é chamada para carregar uma nova cena. A função TP(int num) faz o jogador ser teletransportado para o waypoint desejado, ativa um fade-out se um animatorFade existir, aguarda 2 segundos, move o jogador para o ponto e ativa um fade-in. Em seguida, mensagens de "caminho certo" ou "caminho errado" são mostradas por 3 segundos com sons associados. A função TrocarCena() faz a transição para a cena chamada "Cassino", ativando um fade-out e aguardando 2 segundos antes de carregar a cena. Por fim, ControlarMovimentoDuranteCutscene() controla o movimento do jogador durante uma cutscene, zerando as velocidades de movimento, aguardando a duração da cutscene e restaurando as velocidades iniciais após o término. A função também toca um som de notificação e exibe uma mensagem por 5 segundos, que é fechada com um trigger de animação, antes de exibir uma segunda mensagem que também é fechada da mesma forma. Este script é usado para gerenciar o progresso do jogador em um labirinto, realizar transições de cena e controlar o movimento durante cutscenes, com feedback de mensagens e sons.

# SAPOCALIPSE

```C#
 void Start()
    {
        matarVilao = GetComponent<MatarVilao>();
        corInicial = slider.color;

        StartChargingSuper();

        // Inicializa o slider
        superSlider.maxValue = chargeTime;
        superSlider.value = 0f;

        // Garante que apenas o romarioNormal esteja ativo no início
        romarioNormal.SetActive(true);
        romarioSuper.SetActive(false);

        // Referência ao vilão
    }

    void Update()
    {
        CarregarSuper();
    }

    private void CarregarSuper()
    {
        if (isCharging)
        {
            // Incrementa o tempo de carregamento
            currentChargeTime += Time.deltaTime;
            superSlider.value = currentChargeTime;

            // Se o tempo de carregamento atingir o tempo necessário, o super está pronto
            if (currentChargeTime >= chargeTime)
            {
                isCharging = false;
                isSuperReady = true;
                slider.color = corSuper;
                superSlider.transform.localScale += new Vector3(0.2f, 0.2f, 0.2f);

                Debug.Log("Super carregado e pronto para ativar!");
            }
        }

        // Verifica se o super está pronto e a tecla "R" foi pressionada
        if (isSuperReady && Input.GetKeyDown(KeyCode.R))
        {
            ActivateSuper();
        }

        // Verifica se o super está ativo e diminui o valor do slider
        if (isSuperActive)
        {
            currentChargeTime -= (chargeTime / superDuration) * Time.deltaTime;
            superSlider.value = currentChargeTime;

            // Se o tempo acabar, desative o super
            if (currentChargeTime <= 0f)
            {
                DeactivateSuper();
            }
        }
    }

    public void StartChargingSuper()
    {
        isCharging = true;
        currentChargeTime = 0f;
        isSuperReady = false;
        isSuperActive = false;
    }

    private void ActivateSuper()
    {
        if (isSuperReady)
        {
            Debug.Log("Super ativado!");

            GameObject somChefeMorreu = GameObject.FindWithTag("somsapocalipse");
            if (somChefeMorreu != null)
            {
                AudioSource audioSource = somChefeMorreu.GetComponent<AudioSource>();
                if (audioSource != null)
                {
                    audioSource.Play();
                }
            }

            // Sincroniza posição e rotação
            Vector3 currentPosition = romarioNormal.transform.position;
            Quaternion currentRotation = romarioNormal.transform.rotation;

            romarioSuper.transform.position = currentPosition;
            romarioSuper.transform.rotation = currentRotation;

            // Sincroniza a vida
            vidaRomarioSuper.vidaAtual = vidaRomarioNormal.vidaAtual;

            romarioNormal.SetActive(false);
            romarioSuper.SetActive(true);

            if (vilaoSegueEAtaca != null)
            {
                vilaoSegueEAtaca.player = romarioSuper.transform;
                vilaoSegueEAtaca.vidaPersonagemScript = romarioSuper.GetComponent<VidaPersonagem>();
            }

            if (vidaVilao != null)
            {
                vidaVilao.player = romarioSuper;
                vidaVilao.vidaPersonagem = romarioSuper.GetComponent<VidaPersonagem>();
            }

            if (vilaoAtacaPlayer != null)
            {
                vilaoAtacaPlayer.player = romarioSuper.transform;
                vilaoAtacaPlayer.vidaPersonagemScript = romarioSuper.GetComponent<VidaPersonagem>();
                vilaoAtacaPlayer.açõesPersonagem = romarioSuper.GetComponent<AçõesPersonagem>();
            }

            isSuperActive = true;
            isSuperReady = false;
        }
    }

    private void DeactivateSuper()
    {
        Debug.Log("Super desativado!");
        isSuperActive = false;
        currentChargeTime = 0f;
        superSlider.value = 0f;
        slider.color = corInicial;
        superSlider.transform.localScale -= new Vector3(0.2f, 0.2f, 0.2f);

        // Sincroniza posição e rotação
        Vector3 currentPosition = romarioSuper.transform.position;
        Quaternion currentRotation = romarioSuper.transform.rotation;

        romarioNormal.transform.position = currentPosition;
        romarioNormal.transform.rotation = currentRotation;

        // Sincroniza a vida
        vidaRomarioNormal.vidaAtual = vidaRomarioSuper.vidaAtual;

        romarioSuper.SetActive(false);
        romarioNormal.SetActive(true);

        if (vilaoSegueEAtaca != null)
        {
            vilaoSegueEAtaca.player = romarioNormal.transform;
            vilaoSegueEAtaca.vidaPersonagemScript = romarioNormal.GetComponent<VidaPersonagem>();
        }

        if (vidaVilao != null)
        {
            vidaVilao.player = romarioNormal;
            vidaVilao.vidaPersonagem = romarioNormal.GetComponent<VidaPersonagem>();
        }

        if (vilaoAtacaPlayer != null)
        {
            vilaoAtacaPlayer.player = romarioNormal.transform;
            vilaoAtacaPlayer.vidaPersonagemScript = romarioNormal.GetComponent<VidaPersonagem>();
            vilaoAtacaPlayer.açõesPersonagem = romarioNormal.GetComponent<AçõesPersonagem>();
        }

        StartChargingSuper();
    }
```
Este script é utilizado para gerenciar o modo "super" de um personagem em Unity, permitindo que ele se torne temporariamente mais poderoso. Na função Start(), o script inicializa variáveis, como matarVilao e a cor inicial do slider de carregamento. O método StartChargingSuper() é chamado para configurar o início do carregamento do poder. O slider é configurado com um valor máximo, e o personagem "romarioNormal" é definido como ativo, enquanto "romarioSuper" começa desativado.

No método Update(), o script chama a função CarregarSuper(), que lida com o carregamento do superpoder. Se isCharging for verdadeiro, o tempo de carregamento (currentChargeTime) é incrementado até que atinja chargeTime, momento em que o superpoder está pronto para ser ativado e o slider é modificado. Se a tecla "R" for pressionada e o super estiver pronto, a função ActivateSuper() é chamada. Se o superpoder estiver ativo, o tempo de duração do super é decrementado e, quando chega a 0, a função DeactivateSuper() é chamada.

A função ActivateSuper() ativa o modo super do personagem, sincronizando a posição e rotação de "romarioSuper" com "romarioNormal" e transferindo a vida de um para o outro. A função também ativa o vilão para atacar o personagem super e gerencia componentes de áudio e estado do personagem.

A função DeactivateSuper() reverte o personagem para o estado normal, desativando o modo super e restaurando a posição, rotação e vida. O script garante que os elementos como a interface de carregamento e a cor do slider sejam atualizados para refletir o estado atual do poder.

