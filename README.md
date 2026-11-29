#BHU/26/04/09/0104 Daniel olurotimi oluwapamilerin
#BHU/26/04/05/0088 Daviana Amos Jubril
#BHU/26/04/05/0128 DANKYAL THELNA JOSEPH
#BHU/26/
dictionary = {
    "Yoruba": {
        "Hello": "Bawo",
        "Water": "Omi",
        "Food": "Ounje",
        "House": "Ile",
        "Money": "Owo",
        "Child": "Omo",
        "Mother": "Iya",
        "Father": "Baba",
        "Friend": "Ore",
        "Book": "Iwe",
        "Clothes": "Aso",
        "Shoe": "Bata",
        "Door": "Ilekun",
        "Market": "Oja",
        "Eat": "Jeun",
        "Drink": "Mu",
        "Sleep": "Sun",
        "Go": "Lo",
    },
kuteb_language = {
    "all": "pƐtag",
    "and": "tæ",
    "animal": "ɪmbja",
    "ashes": "íton",
    "at": "tā",
    "back": "īsim",
    "bad": "bɛb",
    "bark": "itʃúk",
    "because": "íkía",
    "belly": "ríʃuá",
    "big": "kuk:",
    "bird": "ku:n",
    "bite": "kúb",
    "black": "tíbjir",
    "blood": "īnje",
    "blow": "ūúm",
    "bone": "ku:kub",
    "breathe": "ija",
    "burn": "twitæn",
    "child": "mbái"
},
hausa_language = {
    "all": "duka",
    "and": "da",
    "animal": "dabba",
    "ashes": "toka",
    "at": "a",
    "back": "baya",
    "bad": "mummuna",
    "bark": "haushi",
    "because": "saboda",
    "belly": "ciki",
    "big": "babba",
    "bird": "tsuntsu",
    "bite": "cizo",
    "black": "baki",
    "blood": "jini",
    "blow": "busa",
    "bone": "kashi",
    "breathe": "numfashi",
    "burn": "kona",
    "child": "yaro"
},

}


def translate_word():
    print("\n===== NIGERIAN LANGUAGE TRANSLATOR =====")
    print("\nAvailable languages:")

    language_options = {
        "1": "Yoruba",
    }

    for number, lang in language_options.items():
        print(number + ". " + lang)

    choice = input("\nChoose a language (1): ").strip()

    selected_language = language_options.get(choice)

    if selected_language is None:
        print("Invalid language selection!")
        return

    print("\nSelected language:", selected_language)

    word = input("Enter an English word: ").strip().title()

    if not word:
        print("Please enter a word!")
        return

    # Access the specific language dictionary
    current_dict = dictionaries[selected_language]

    if word in current_dict:
        print("\nTranslation found!")
        print("English:", word)
        print(selected_language + ":", current_dict[word])

    else:
        print("\nSorry! This word is not in our dictionary.")

        add = input(
            "Would you like to add this word? (yes/no): "
        ).strip().lower()

        if add == "yes":
            translation = input(
                "Enter the " + selected_language + " translation: "
            ).strip()

            if translation:
                current_dict[word] = translation

                print("\nWord added successfully!")
                print("English:", word)
                print(selected_language + ":", translation)
            else:
                print("Translation cannot be empty.")
        else:
            print("Word was not added.")


# Main program loop
while True:
    translate_word()

    again = input(
        "\nWould you like to translate another word? (yes/no): "
    ).strip().lower()

    if again != "yes":
        print("\nThank you for using Nigerian Language Translator!")
        print("Goodbye!")
        break
