
def count_words_starting_with(text, letter):
    words = text.split()
    return sum(1 for word in words if word.lower().startswith(letter.lower()))

if __name__ == "__main__":
    sentence = "Daily development drives determination"
    target_letter = "d"

    print(f"Sentence: {sentence}")
    print(
        f"Words starting with '{target_letter}': "
        f"{count_words_starting_with(sentence, target_letter)}"
    )
