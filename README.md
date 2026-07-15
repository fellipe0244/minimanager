# 💻 Consumo Win - Monitor de Hardware

O **Consumo Win** é um monitor de hardware leve, elegante e altamente personalizável para Windows. Fica a flutuar no ecrã de forma discreta ou pode ser "colado" à barra de tarefas como um *widget* nativo, fornecendo dados em tempo real sobre a saúde do seu computador com alertas visuais (efeito néon) e sonoros.

## ✨ Principais Funcionalidades

* **📊 Monitorização Abrangente:** Acompanhe em tempo real o uso de **CPU, Memória RAM, Disco (I/O), GPU e Latência de Rede (Ping)**.
* **🚨 Alertas Néon e Sonoros:** Quando um componente atinge níveis críticos, o texto aumenta e pisca com cores néon vibrantes, acompanhado por um alerta sonoro (som clássico de Erro Crítico do Windows 7 ou personalizado).
* **🖱️ Arrastar e Largar (Livre):** Não tem margens! Clique em qualquer parte do fundo preto para arrastar o monitor para qualquer ecrã.
* **📏 Redimensionamento Dinâmico:** Passe o rato na margem direita do monitor e arraste para ajustar a largura de acordo com a sua preferência.
* **🧲 Modo Widget:** Opção para "grudar" perfeitamente na barra de tarefas do Windows, sem tapar o relógio ou os ícones de sistema.
* **⚙️ Bandeja do Sistema (System Tray):** Oculte, mostre ou aceda às configurações facilmente através do ícone perto do relógio.
* **💾 Memória Inteligente:** O programa guarda a sua última posição, tamanho e definições num ficheiro `config.json`.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

* **Python 3**
* **Tkinter** (Interface gráfica nativa e leve)
* **psutil** (Leitura de CPU, RAM e Disco)
* **GPUtil** & **Subprocess** (Leitura dinâmica de placas gráficas NVIDIA, AMD e Intel)
* **ping3** (Monitorização de latência da Internet)
* **pystray** & **Pillow** (Gestão do ícone na bandeja do sistema)

---

## Necessario python instalado na máquina para o uso

## Versoes de Download:
https://github.com/fellipe0244/minimanager/releases/tag/releases
ConsumoWin/
│
├── monitor.py                 # Código principal da aplicação
├── icon.ico                   # Ícone do programa (Bandeja e .exe)
├── config.json                # Ficheiro gerado automaticamente com as configurações
└── affter/                    # Pasta de ficheiros de áudio
    └── Critical error.wav     # Som de alerta (formato WAV)
