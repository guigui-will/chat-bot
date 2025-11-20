# file: chatbot_com_senha.py

SENHA = "1234"  # você pode trocar pela senha que quiser

def responder(mensagem: str) -> str:
    mensagem = mensagem.lower()

    if "oi" in mensagem or "olá" in mensagem:
        return "Oi! Tudo bem com você?"
    elif "como você está" in mensagem:
        return "Estou funcionando perfeitamente 😎"
    elif "qual seu nome" in mensagem:
        return "Eu sou um chatbot em Python!"
    elif "tchau" in mensagem:
        return "Até mais! 👋"
    else:
        return "Não entendi... pode repetir?"

def main():
    print("Chatbot protegido por senha 🔒")

    senha_digitada = input("Digite a senha para acessar: ")
    if senha_digitada != SENHA:
        print("Senha incorreta! Acesso negado ❌")
        return

    print("Senha correta! Bem-vindo ao chatbot ✅")
    print("Digite 'sair' para encerrar.")

    while True:
        user_input = input("Você: ")
        if user_input.lower() == "sair":
            print("Chatbot: Encerrando conversa. Até logo!")
            break
        resposta = responder(user_input)
        print("Chatbot:", resposta)

if __name__ == "__main__":
    main()# chat-bot
