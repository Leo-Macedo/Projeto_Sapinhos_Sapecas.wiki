Scripts Essenciais da Fase 2
# SENHA
```C#
void Start()
    {
        // Adiciona um ouvinte de clique a cada botão numérico
        for (int i = 0; i < numberButtons.Length; i++)
        {
            int number = i + 1; // Define o número correspondente ao botão
            numberButtons[i].onClick.AddListener(() => OnNumberButtonClick(number));
        }
    }

    void Update() { }

    // Adiciona o número clicado à senha inserida e atualiza a exibição
    public void OnNumberButtonClick(int number)
    {
        if (senhainserida.Length < 4) // Verifica se a senha inserida tem menos de 4 dígitos
        {
            senhainserida += number.ToString(); // Adiciona o número à senha inserida
            telasenha.text = senhainserida; // Atualiza o texto da senha
        }
    }

    // Verifica se a senha inserida está correta e realiza ações apropriadas
    public void CheckPassword()
    {
        if (senhainserida == senhacorreta) // Verifica se a senha inserida é a correta
        {
            Debug.Log("Senha correta!"); // Mensagem de sucesso no console
            txtsenhacorreta.SetActive(true); // Ativa a mensagem de senha correta
            senhainserida = ""; // Limpa a senha inserida
            telasenha.text = senhainserida; // Atualiza o texto da senha
            porta.SetActive(true); // Ativa a porta
            animatoPorta.SetTrigger("abrir");
            somCerto.Play();
        }
        else
        {
            Debug.Log("Senha incorreta!"); // Mensagem de erro no console
            senhainserida = ""; // Limpa a senha inserida
            telasenha.text = senhainserida; // Atualiza o texto da senha
            txtsenhaincorreta.SetActive(true); // Ativa a mensagem de senha incorreta
            Invoke("TxtSenhaDesativar", 2); // Desativa a mensagem de senha incorreta após 2 segundos
            somErrado.Play();
        }
    }

    // Desativa a mensagem de senha incorreta
    public void TxtSenhaDesativar()
    {
        txtsenhaincorreta.SetActive(false);
    }

    // Fecha o painel da senha e altera o estado do cursor
    public void Fechar()
    {
        painelsenha.SetActive(false); // Desativa o painel da senha
        Cursor.lockState = CursorLockMode.Locked; // Trava o cursor
        Cursor.visible = false; // Torna o cursor invisível
        controleSensibilidadeCamera.podePausar = true;
    }

    // Ativa a mensagem de interagir com a senha e abre o painel quando a tecla F é pressionada
    public void OnTriggerStay(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
            cliqueaqui.SetActive(true); // Ativa a mensagem de interagir

        if (Input.GetKeyDown(KeyCode.F)) // Verifica se a tecla F foi pressionada
        {
            Cursor.lockState = CursorLockMode.None; // Destrava o cursor
            Cursor.visible = true; // Torna o cursor visível
            painelsenha.SetActive(true); // Ativa o painel da senha
            controleSensibilidadeCamera.podePausar = false;
        }
    }

    // Desativa a mensagem de interagir quando o jogador sai da área de colisão
    void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
            cliqueaqui.SetActive(false); // Desativa a mensagem de interagir
    }
```
Este código gerencia a interação de um painel de senha em um jogo, onde o jogador pode inserir uma senha numérica, verificá-la e, com base na entrada, realizar ações específicas. A funcionalidade é implementada em um script C# para ser utilizado no Unity, que usa componentes da interface de usuário e sistemas de colisão para interações.

Na função Start, o script adiciona um ouvinte de clique a cada botão numérico. Para isso, ele percorre um array chamado numberButtons e associa uma função OnNumberButtonClick a cada botão, passando o número correspondente (1 a 9) como argumento quando o botão é clicado.

A função OnNumberButtonClick(int number) é chamada quando um botão numérico é clicado. Ela adiciona o número ao final da senha que está sendo inserida, representada pela variável senhainserida, desde que essa senha tenha menos de 4 dígitos. Após adicionar o número, a função atualiza o texto exibido no painel (telasenha) para refletir a senha inserida.

A função CheckPassword() é responsável por verificar se a senha inserida é a correta. Se a senha for igual à senhacorreta, o script realiza as seguintes ações: exibe uma mensagem de sucesso (txtsenhacorreta), limpa a senha inserida, atualiza a exibição da senha, ativa um objeto porta e dispara uma animação para abrir a porta (animatoPorta). Além disso, um som de sucesso (somCerto) é tocado. Se a senha estiver incorreta, uma mensagem de erro é exibida (txtsenhaincorreta), a senha inserida é limpa, e após 2 segundos a mensagem de erro é desativada com Invoke("TxtSenhaDesativar", 2). Um som de erro (somErrado) também é tocado.

A função TxtSenhaDesativar() desativa a mensagem de erro de senha incorreta.

A função Fechar() fecha o painel da senha (painelsenha), trava o cursor do jogo (Cursor.lockState = CursorLockMode.Locked) e torna o cursor invisível (Cursor.visible = false). Ela também ativa a capacidade de pausa da câmera através de controleSensibilidadeCamera.podePausar = true.

Na função OnTriggerStay(Collider other), quando um objeto com a tag "Player" entra na área de colisão, uma mensagem de interagir (cliqueaqui) é exibida. Se a tecla F for pressionada, o cursor é destravado (Cursor.lockState = CursorLockMode.None), a visibilidade do cursor é ativada (Cursor.visible = true), e o painel de senha (painelsenha) é mostrado. A pausa da câmera é desativada com controleSensibilidadeCamera.podePausar = false.

Por fim, a função OnTriggerExit(Collider other) desativa a mensagem de interagir quando o jogador sai da área de colisão.

# MOVIMENTAÇÃO CAPANGA GUARDA
```C#
void Start()
    {
        anim = GetComponent<Animator>();
    }

    private void Update()
    {
        if (podeMover && pontoAtual < pontosCaminho.Length)
        {
            moveAtePonto(pontosCaminho[pontoAtual]);

            if (Vector3.Distance(transform.position, pontosCaminho[pontoAtual].position) < 1f)
            {
                if (andandoFrente)
                {
                    pontoAtual++;
                }
                else
                {
                    pontoAtual--;
                }

                if (pontoAtual == pontosCaminho.Length)
                {
                    andandoFrente = false;
                    pontoAtual--;
                    StartCoroutine(IntervaloParado());
                }

                if (pontoAtual == -1)
                {
                    andandoFrente = true;
                    pontoAtual++;
                    StartCoroutine(IntervaloParado());
                }
            }
        }
    }

    IEnumerator IntervaloParado()
    {
        podeMover = false;

        yield return new WaitForSeconds(5f);

        podeMover = true;
    }

    private void moveAtePonto(Transform targetPoint)
    {
        Vector3 direction = (targetPoint.position - transform.position).normalized;
        transform.position += direction * speed * Time.deltaTime;
        var rotation = Quaternion.LookRotation(targetPoint.position - transform.position);
        transform.rotation = Quaternion.Slerp(transform.rotation, rotation, Time.deltaTime * 2);
    }
```
 Este script em C# para Unity controla o movimento de um objeto ao longo de um caminho definido por pontos específicos. No início, a função Start() inicializa uma variável anim com o componente Animator do objeto, permitindo o controle de animações. A função Update() é chamada a cada frame e verifica se o objeto pode se mover (podeMover) e se o pontoAtual está dentro dos limites do array pontosCaminho. Se essas condições forem atendidas, o script chama a função moveAtePonto() para mover o objeto em direção ao ponto de destino. Quando a distância entre a posição do objeto e o ponto de caminho é menor que 1 unidade, o pontoAtual é incrementado ou decrementado dependendo da direção (andandoFrente). Se o pontoAtual atingir o final do array, a direção é invertida (andandoFrente = false) e a corrotina IntervaloParado() é chamada para pausar o movimento por 5 segundos. Se o pontoAtual for -1, a direção é revertida para frente (andandoFrente = true) e a corrotina IntervaloParado() é chamada novamente. A corrotina IntervaloParado() define podeMover como false, pausa o movimento do objeto por 5 segundos e depois permite que o objeto retome o movimento. A função moveAtePonto() calcula a direção para alcançar o ponto de destino e move o objeto nessa direção. A rotação é ajustada para que o objeto olhe em direção ao ponto de destino usando Quaternion.LookRotation() e suavizada com Quaternion.Slerp() para um movimento mais natural. A posição do objeto é atualizada de acordo com a velocidade (speed) e o tempo (Time.deltaTime), garantindo um movimento fluido. O script faz com que o objeto percorra o caminho repetidamente, invertendo a direção ao atingir o início ou o fim do caminho e pausando por 5 segundos antes de continuar.

# CAPANGA PEGA PLAYER
```C#
void Start()
    {
        ficarInvisivel = player.GetComponent<FicarInvisivel>();
        
        if (enemySpotlight != null)
        {
            enemySpotlight.color = originalColor;
        }
    }

    void Update()
    {
        if (!pegou)
        {

            // Verifica se o jogador est� dentro do alcance da vis�o do inimigo
            if (PlayerNaArea() && !ficarInvisivel.isInvisible)
            {
                StartCoroutine(perseguirPlayer());
                pegou = true;
            }
            else
            {
                // Volta a cor original do Spot Light
                enemySpotlight.color = originalColor;
            }
        }
        else
        {
            // Muda a cor do Spot Light para vermelho
            enemySpotlight.color = alertColor;
        }
    }

    IEnumerator perseguirPlayer()
{
    gameObject.tag = "capanga";
    GetComponent<CapangaSegueEMorre>().enabled = true;
    GetComponent<NavMeshAgent>().enabled = true;
    GetComponent<CapangaMovimentacao>().enabled = false;

    GameObject sireneObj = GameObject.FindWithTag("sirene");
    if (sireneObj != null)
    {
        AudioSource sireneAudio = sireneObj.GetComponent<AudioSource>();
        if (sireneAudio != null)
        {
            sireneAudio.Play();
        }
    }
    yield return new WaitForSeconds(1f);

    // Toca o som de perseguição, verificando antes se já não está tocando
    GameObject perseguirObj = GameObject.FindWithTag("perseguir");
    if (perseguirObj != null)
    {
        AudioSource perseguirAudio = perseguirObj.GetComponent<AudioSource>();
        if (perseguirAudio != null && !perseguirAudio.isPlaying)
        {
            perseguirAudio.Play();
        }
    }
}

    

    bool PlayerNaArea()
    {
        // Calcula a dire��o do inimigo para o jogador
        Vector3 directionToPlayer = player.GetComponent<Transform>().position - transform.position;

        // Verifica se o jogador est� dentro do cone de vis�o do Spot Light
        float angleToPlayer = Vector3.Angle(transform.forward, directionToPlayer);

        if (angleToPlayer < enemySpotlight.spotAngle / 2 && directionToPlayer.magnitude <= detectionRange)
        {
            // Verifica se h� algum objeto na linha de vis�o que est� em uma layer que bloqueia a vis�o
            if (!Physics.Linecast(transform.position, player.GetComponent<Transform>().position, LayersBloqueadas))
            {
                return true; // Retorna verdadeiro se n�o houver bloqueio
            }
        }

        return false; // Retorna falso se o jogador estiver fora da vis�o ou bloqueado
    }
```
 Este script em C# para Unity gerencia a detecção e perseguição de um inimigo em relação a um jogador. Na função Start(), o script inicializa a variável ficarInvisivel com o componente FicarInvisivel do jogador e, se a luz do inimigo (enemySpotlight) não for nula, define sua cor para a cor original. Na função Update(), o script verifica se a variável pegou é false, indicando que o jogador ainda não foi detectado. Se o jogador estiver na área de detecção do inimigo e o jogador não estiver invisível, a cor da luz do inimigo muda para indicar que ele está alerta e a cor de alerta é definida. Se o jogador sair da área de visão, a cor da luz retorna à cor original.

A função perseguirPlayer() é chamada em uma corrotina para iniciar a perseguição. Ela altera a tag do objeto para "capanga", ativa os componentes CapangaSegueEMorre e NavMeshAgent, e desativa CapangaMovimentacao. Se houver um objeto de sirene com a tag "sirene", a função toca o áudio de sirene. Em seguida, após 1 segundo, a função verifica se há um objeto com a tag "perseguir" e toca o áudio de perseguição, caso ainda não esteja tocando.

A função PlayerNaArea() verifica se o jogador está dentro do alcance de visão do inimigo. Ela calcula a direção do inimigo para o jogador e o ângulo entre a direção do inimigo e a posição do jogador. Se o ângulo for menor que a metade do ângulo do cone de visão da luz do inimigo (enemySpotlight.spotAngle) e a distância até o jogador for menor que detectionRange, a função verifica se há algum objeto obstruindo a linha de visão, usando Physics.Linecast(). Se não houver obstrução, retorna true, indicando que o jogador está visível. Caso contrário, retorna false, sinalizando que o jogador está fora da visão ou bloqueado.

# INVISIBILIDADE ANFÍBIA
```C#
  void Start()
    {
        StartChargingSuper();
        corInicial = slider.color;

        // Inicializa o slider
        superSlider.maxValue = chargeTime;
        superSlider.value = 0f;
    }

    private void Update()
    {
        CarregarSuper();
    }

    public void StartChargingSuper()
    {
        isCharging = true;
        currentChargeTime = 0f;
        isSuperReady = false;
        isSuperActive = false;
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

        // Verifica se o super está pronto e a tecla "I" foi pressionada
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

    private void ActivateSuper()
    {
        if (isSuperReady)
        {
            somIA.Play();
            isInvisible = true;
            isSuperActive = true; // Super foi ativado
            isSuperReady = false; // Não pode ativar novamente até recarregar
            SetVisibility(isInvisible);
            GameObject prefab = Resources.Load<GameObject>("anfibia");
            Instantiate(prefab, ponto.position, ponto.rotation);// Torna o objeto invisível
        }
    }

    private void DeactivateSuper()
    {
        isInvisible = false;
        isSuperActive = false;
        slider.color = corInicial;
        superSlider.transform.localScale -= new Vector3(0.2f, 0.2f, 0.2f);
        // Super foi desativado
        currentChargeTime = 0f;
        superSlider.value = 0f;
        StartChargingSuper();
        SetVisibility(isInvisible);
    }

    private void SetVisibility(bool invisible)
    {
        if (objetoInvisivel != null)
        {
            objetoInvisivel.SetActive(invisible);
        }

        if (objetoColorido != null)
        {
            objetoColorido.SetActive(!invisible);
        }
    }
```

Este script em C# para Unity é usado para implementar um poder especial de invisibilidade, controlado por um slider de carregamento. Na função Start(), o carregamento do poder é iniciado com StartChargingSuper(), e a cor inicial do slider é armazenada. O slider é configurado com um valor máximo de chargeTime e um valor inicial de 0f.

A função Update() chama CarregarSuper() a cada frame para gerenciar o carregamento e a ativação do poder. Na função CarregarSuper(), se isCharging for verdadeiro, o tempo de carregamento é incrementado em Time.deltaTime, e o valor do slider é atualizado. Quando o tempo de carregamento atinge ou ultrapassa chargeTime, o poder é considerado pronto (isSuperReady), e a cor do slider muda para corSuper enquanto o tamanho do slider aumenta levemente. Se a tecla "R" for pressionada e o poder estiver pronto, ActivateSuper() é chamado para ativar o superpoder.

Se o superpoder estiver ativo, o tempo de duração do poder é contado para diminuir o valor do slider. Quando o tempo chega a 0, DeactivateSuper() é chamada, desativando o poder. Durante a ativação do poder, o som somIA é reproduzido, e a visibilidade é definida como false (invisível). Um prefab chamado "anfibia" é instanciado na posição e rotação de ponto.

A função DeactivateSuper() redefine o status do poder, zera o tempo de carregamento, redefine a cor do slider e chama StartChargingSuper() para reiniciar o processo de carregamento. A visibilidade é restaurada, e o slider volta a ter seu tamanho original.

A função SetVisibility(bool invisible) controla a visibilidade dos objetos. Se objetoInvisivel for diferente de null, ele será ativado ou desativado com base no valor de invisible. O objeto objetoColorido, se existir, terá seu estado oposto ao de objetoInvisivel.

O script possibilita a ativação de um poder especial que torna o jogador invisível por um tempo limitado, com um sistema de carregamento visualizado em um slider.

# ESCUDO FUNCIONANDO

```C#
void Start() { }

    void Update()
    {
        AtivarEscudo();
        if( contadorEscudo == 3)
        {
            animatoPorta.SetTrigger("abrir");
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("escudo"))
        {
            PegarEscudo(other);
        }
    }

    public void PegarEscudo(Collider other)
    {
        Destroy(other.gameObject);
        contadorEscudo += 1;
        somPegou.Play();
        txtEscudosPegos.text = contadorEscudo + "";
    }

    public void AtivarEscudo()
    {
        if (Input.GetKeyDown(KeyCode.F) && contadorEscudo > 0)
        {
            escudo.SetActive(true);
            escudoAtivo = true;
            contadorEscudo -= 1;
            txtEscudosPegos.text = contadorEscudo + "";
            Invoke("DesativarEscudo", 2);
        }
    }

    public void DesativarEscudo()
    {
        escudo.SetActive(false);
        escudoAtivo = false;
    }

```
Este script em C# para Unity é usado para gerenciar um sistema de escudos no jogo. Na função Start(), nenhuma ação é realizada, pois está vazia. A função Update() é chamada a cada frame e chama a função AtivarEscudo() para verificar se o jogador pressionou a tecla "F" para ativar o escudo. Se o contadorEscudo for igual a 3, o gatilho de animação animatoPorta.SetTrigger("abrir") é acionado para abrir a porta.

A função OnTriggerEnter(Collider other) é chamada quando o jogador entra em colisão com um objeto. Se o objeto tiver a tag "escudo", a função PegarEscudo() é chamada, que destrói o objeto de escudo, incrementa contadorEscudo em 1, reproduz um som de "pegou" (somPegou.Play()) e atualiza o texto txtEscudosPegos para refletir a quantidade de escudos coletados.

A função AtivarEscudo() é chamada para ativar o escudo se a tecla "F" for pressionada e o contadorEscudo for maior que 0. Isso faz com que o escudo se torne ativo (escudo.SetActive(true)) e escudoAtivo seja definido como true. O contadorEscudo é decrementado em 1, e o texto de escudos coletados é atualizado. A função Invoke("DesativarEscudo", 2) é usada para chamar a função DesativarEscudo() após 2 segundos, desativando o escudo.

A função DesativarEscudo() desativa o escudo e define escudoAtivo como false.

O script permite ao jogador coletar escudos, ativá-los por um curto período e ver a quantidade de escudos coletados, assim como abrir uma porta quando o número de escudos chega a 3.