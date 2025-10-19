meme_dict = {
            "CRINGE": "Qualcosa di eccezionalmente strano o imbarazzante",
            "LOL": "Una risposta comune a qualcosa di divertente",
            'SHEESH': 'leggera disapprovazione',
            'CREEPY': 'spaventoso, inquietante',
            'PARA': 'preoccuparsi per qualcosa, paranoiarsi'
            }

print('ciao, benvenuto nel dizionario delle nuove generazioni, scrivi una parola recente per scoprirne il significato')

for i in range(5):
    parola = input("Scrivi una parola che non capisci (usa solo lettere maiuscole!): ")
    
    if parola in meme_dict.keys():
        if parola == 'CRINGE':
            print('Cringe =',meme_dict['CRINGE'])
        if parola == 'LOL':
            print('Lol =',meme_dict['LOL'])
        if parola == 'SHEESH':
            print('Sheesh =',meme_dict['SHEESH'])
        if parola == 'CREEPY':
            print('Creepy =',meme_dict['CREEPY'])
        if parola == 'PARA':
            print('Para =',meme_dict['PARA'])
    else:
        print("metti un'altra parola")
