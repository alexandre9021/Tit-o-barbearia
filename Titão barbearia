<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Titão Barbearia | Agendamento</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Oswald:wght@400;700&family=Roboto:wght@300;400;700&display=swap');

    :root {
      --dourado: #d4af37;
      --preto: #0f0f0f;
      --cinza: #5e5858;
      --cinza-claro: #2a2a2a;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Roboto', sans-serif;
      background: var(--preto);
      color: #fff;
      line-height: 1.6;
      padding: 20px;
    }

   .container { max-width: 500px; margin: 0 auto; }

    h1 {
      font-family: 'Oswald', sans-serif;
      text-align: center;
      color: var(--dourado);
      margin-bottom: 10px;
      font-size: 2.5rem;
    }

   .horarios {
      background: var(--cinza-claro);
      padding: 15px;
      border-radius: 8px;
      margin-bottom: 25px;
      border-left: 4px solid var(--dourado);
    }
   .horarios p { margin: 3px 0; font-size: 14px; }
   .horarios b { color: var(--dourado); }

    label {
      display: block;
      margin-top: 15px;
      margin-bottom: 5px;
      color: var(--dourado);
      font-weight: 700;
    }

   .lista-servicos label,.Produtos label {
      display: block;
      background: var(--cinza-claro);
      padding: 12px;
      margin-bottom: 8px;
      border-radius: 8px;
      cursor: pointer;
      border: 1px solid #444;
      color: #fff;
      font-weight: 400;
    }
   .lista-servicos label:hover,.Produtos label:hover { border-color: var(--dourado); }
    input[type="checkbox"] {
      margin-right: 10px;
      accent-color: var(--dourado);
      transform: scale(1.2);
    }

    input, select, button {
      width: 100%;
      padding: 12px;
      border: 1px solid #4e4b4b;
      border-radius: 8px;
      background: var(--cinza-claro);
      color: #fff;
      font-size: 16px;
    }

    input:focus, select:focus { outline: 1px solid var(--dourado); }
    select:disabled { opacity: 0.4; cursor: not-allowed; }

   .linha-data-hora {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    button {
      background: var(--dourado);
      color: var(--preto);
      font-weight: 700;
      margin-top: 20px;
      cursor: pointer;
      border: none;
      text-transform: uppercase;
      transition: 0.3s;
    }
    button:hover { background: #b8941f; }

    #total {
      margin-top: 15px;
      color: var(--dourado);
      font-weight: bold;
      font-size: 22px;
      text-align: center;
      background: var(--cinza-claro);
      padding: 10px;
      border-radius: 8px;
      border: 1px solid var(--dourado);
    }

   .card-ag {
      background: var(--cinza-claro);
      padding: 15px;
      border-radius: 8px;
      margin-top: 15px;
      border-left: 4px solid var(--dourado);
    }
   .card-ag b { color: var(--dourado); }
   .btn-whats { background: #25D366; color: #fff; margin-top: 10px; }
   .btn-del { background:#c0392b; padding:8px; margin-top:10px; width: auto; }
  </style>
</head>
<body>
  <div class="container">
    <h1>✂️ Titão Barbearia</h1>

    <div class="horarios">
      <b>Horário de Funcionamento:</b>
      <p>Domingo: 09:00h às 13:00h</p>
      <p>Segunda-feira: Fechada</p>
      <p>Terça-feira: 09:00h às 20:00h</p>
      <p>Quarta-feira: 09:00h às 20:00h</p>
      <p>Quinta-feira: 09:00h às 20:00h</p>
      <p>Sexta-feira: 08:00h às 20:00h</p>
      <p>Sábado: 07:00h às 20:00h</p>
    </div>

    <label>Seu Nome:</label>
    <input type="text" id="nome" placeholder="Digite seu nome">

    <label>WhatsApp:</label>
    <input type="tel" id="telefone" placeholder="(11) 99999-9999">

    <p><b>Selecione os serviços:</b></p>
    <div class="lista-servicos">
      <label>
        <input type="checkbox" name="servico" value="Corte Masculino" data-preco="40">
        Corte Masculino - R$ 40
      </label>
      <label>
        <input type="checkbox" name="servico" value="Corte Feminino" data-preco="50">
        Corte Feminino - R$ 50
      </label>
      <label>
        <input type="checkbox" name="servico" value="Barba" data-preco="25">
        Barba - R$ 25
      </label>
      <label>
        <input type="checkbox" name="servico" value="Sobrancelha" data-preco="15">
        Sobrancelha - R$ 15
      </label>
      <label>
        <input type="checkbox" name="servico" value="Pezinho" data-preco="15">
        Pezinho - R$ 15
      </label>
    </div>

    <p style="margin-top:20px;"><b>Produtos:</b></p>
    <div class="Produtos">
      <label>
        <input type="checkbox" name="servico" value="Gel 250G" data-preco="15">
        Gel 250G - R$ 15
      </label>
      <label>
        <input type="checkbox" name="servico" value="Gel 500G" data-preco="25">
        Gel 500G - R$ 25
      </label>
      <label>
        <input type="checkbox" name="servico" value="Laque 400ML" data-preco="45">
        Laque 400ML - R$ 45
      </label>
      <label>
        <input type="checkbox" name="servico" value="Relaxamento" data-preco="35">
        Relaxamento Capilar - R$ 35
      </label>
    </div>

    <div id="total">Total: R$ 0</div>

    <div class="linha-data-hora">
      <div>
        <label>Data:</label>
        <input type="date" id="data">
      </div>
      <div>
        <label>Horário:</label>
        <select id="horario" disabled>
          <option value="">Escolha a data primeiro</option>
        </select>
      </div>
    </div>

    <label>Barbeiro:</label>
    <select id="barbeiro">
      <option value="Titão">Titão</option>
    </select>

    <button onclick="agendar()">Salvar Agendamento</button>

    <div id="lista-agendamentos"></div>
  </div>

  <script>
    const NUMERO_BARBEARIA = "5511986642547";

    let agendamentos = JSON.parse(localStorage.getItem('titao_agendamentos')) || [];
    mostrarAgendamentos();

    const inputData = document.getElementById('data');
    const selectHorario = document.getElementById('horario');

    // Bloqueia datas passadas e segunda-feira
    function configurarData() {
      const hoje = new Date();
      hoje.setHours(0,0,0,0);
      inputData.min = hoje.toISOString().split('T')[0];

      // Define max pra 60 dias na frente
      const max = new Date();
      max.setDate(max.getDate() + 60);
      inputData.max = max.toISOString().split('T')[0];
    }
    configurarData();

    document.querySelector('.container').addEventListener('change', atualizarTotal);
    inputData.addEventListener('change', gerarHorarios);

    function atualizarTotal() {
      const servicosMarcados = document.querySelectorAll('input[name="servico"]:checked');
      let total = 0;
      servicosMarcados.forEach(cb => total += Number(cb.dataset.preco));
      document.getElementById('total').innerText = `Total: R$ ${total}`;
    }

    function gerarHorarios() {
      const dataEscolhida = inputData.value;
      selectHorario.innerHTML = '';
      selectHorario.disabled = false;

      if (!dataEscolhida) {
        selectHorario.innerHTML = '<option value="">Escolha a data primeiro</option>';
        selectHorario.disabled = true;
        return;
      }

      const data = new Date(dataEscolhida + 'T00:00:00');
      const dia = data.getDay(); // 0=Dom, 1=Seg, 2=Ter, 3=Qua, 4=Qui, 5=Sex, 6=Sab

      // Segunda fechada
      if (dia === 1) {
        selectHorario.innerHTML = '<option value="">Fechado na segunda</option>';
        selectHorario.disabled = true;
        return;
      }

      let horaInicio, horaFim;

      // Domingo: 09:00 às 13:00 -> último horário 12:30
      if (dia === 0) { horaInicio = 9; horaFim = 12.5; }
      // Ter/Qua/Qui: 09:00 às 20:00 -> último horário 19:30
      if (dia >= 2 && dia <= 4) { horaInicio = 9; horaFim = 19.5; }
      // Sexta: 08:00 às 20:00 -> último horário 19:30
      if (dia === 5) { horaInicio = 8; horaFim = 19.5; }
      // Sábado: 07:00 às 20:00 -> último horário 19:30
      if (dia === 6) { horaInicio = 7; horaFim = 19.5; }

      // Gera os slots de 30 em 30min
      selectHorario.innerHTML = '<option value="">Selecione o horário</option>';
      for (let h = horaInicio; h <= horaFim; h += 0.5) {
        const horas = Math.floor(h);
        const minutos = (h % 1) === 0? '00' : '30';
        const horarioTexto = `${String(horas).padStart(2, '0')}:${minutos}`;
        selectHorario.innerHTML += `<option value="${horarioTexto}">${horarioTexto}</option>`;
      }

      // Se for hoje, remove horários que já passaram
      const hoje = new Date();
      if (data.toDateString() === hoje.toDateString()) {
        const horaAtual = hoje.getHours() + hoje.getMinutes() / 60;
        [...selectHorario.options].forEach(opt => {
          if (opt.value) {
            const [h, m] = opt.value.split(':');
            const horaOpt = parseInt(h) + parseInt(m) / 60;
            if (horaOpt <= horaAtual) opt.remove();
          }
        });

        if (selectHorario.options.length === 1) {
          selectHorario.innerHTML = '<option value="">Sem horários hoje</option>';
          selectHorario.disabled = true;
        }
      }
    }

    function agendar() {
      const nome = document.getElementById('nome').value.trim();
      const telefone = document.getElementById('telefone').value.trim();
      const data = inputData.value;
      const horario = selectHorario.value;
      const barbeiro = document.getElementById('barbeiro').value;
      const servicosMarcados = document.querySelectorAll('input[name="servico"]:checked');

      if (!nome ||!telefone ||!data ||!horario || servicosMarcados.length === 0) {
        alert('Preencha todos os campos e selecione data + horário!');
        return;
      }

      let total = 0;
      const listaServicos = [];
      servicosMarcados.forEach(cb => {
        listaServicos.push(cb.value);
        total += Number(cb.dataset.preco);
      });

      const dataFormatada = new Date(data + 'T' + horario).toLocaleString('pt-BR', {
        dateStyle: 'short',
        timeStyle: 'short'
      });

      const novo = {
        nome,
        telefone,
        servico: listaServicos.join(', '),
        total: total,
        data: dataFormatada,
        barbeiro
      };

      agendamentos.push(novo);
      localStorage.setItem('titao_agendamentos', JSON.stringify(agendamentos));
      mostrarAgendamentos();
      limparCampos();
      alert('Agendamento salvo!');
    }

    function mostrarAgendamentos() {
      const lista = document.getElementById('lista-agendamentos');
      lista.innerHTML = '<h3 style="color: var(--dourado); margin-top: 30px;">Seus Horários:</h3>';

      if(agendamentos.length === 0) {
        lista.innerHTML += '<p style="color:#777; margin-top:10px;">Nenhum agendamento ainda.</p>';
        return;
      }

      agendamentos.forEach((ag, index) => {
        lista.innerHTML += `
          <div class="card-ag">
            <b>${ag.nome}</b> - ${ag.telefone}<br>
            ${ag.servico}<br>
            <b style="color:var(--dourado);">Total: R$ ${ag.total}</b><br>
            ${ag.data} com ${ag.barbeiro}<br>
            <button class="btn-whats" onclick="enviarWhats(${index})">Confirmar no WhatsApp</button>
            <button class="btn-del" onclick="cancelar(${index})">Cancelar</button>
          </div>
        `;
      });
    }

    function enviarWhats(index) {
      const ag = agendamentos[index];
      const msg = `Fala Titão Barbearia! ✂️%0A%0AQuero confirmar:%0A*Nome:* ${ag.nome}%0A*Telefone:* ${ag.telefone}%0A*Serviço:* ${ag.servico}%0A*Total:* R$ ${ag.total}%0A*Data/Hora:* ${ag.data}%0A*Barbeiro:* ${ag.barbeiro}`;
      window.open(`https://wa.me/${NUMERO_BARBEARIA}?text=${msg}`, '_blank');
    }

    function cancelar(index) {
      agendamentos.splice(index, 1);
      localStorage.setItem('titao_agendamentos', JSON.stringify(agendamentos));
      mostrarAgendamentos();
    }

    function limparCampos() {
      document.getElementById('nome').value = '';
      document.getElementById('telefone').value = '';
      inputData.value = '';
      selectHorario.innerHTML = '<option value="">Escolha a data primeiro</option>';
      selectHorario.disabled = true;
      document.querySelectorAll('input[name="servico"]').forEach(cb => cb.checked = false);
      atualizarTotal();
    }
  </script>
</body>
</html>
