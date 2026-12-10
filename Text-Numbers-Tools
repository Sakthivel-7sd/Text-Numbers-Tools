
def word_count(sentence):
    words = sentence.split()
    return len(words)


def longest_word(sentence):
    words = sentence.split()

    if len(words) == 0:
        return "No words"

    return max(words, key=len)


def reverse_sentence(sentence):
    return sentence[::-1]


def check_prime(number):
    if number <= 1:
        return False

    for i in range(2, number):
        if number % i == 0:
            return False

    return True


sentence = input("Enter a sentence: ")
number = int(input("Enter a number: "))

print("\n----- OUTPUT -----")
print("Word Count:", word_count(sentence))
print("Longest Word:", longest_word(sentence))
print("Reverse Sentence:", reverse_sentence(sentence))

if check_prime(number):
    print("Prime Number: Yes")
else:
    print("Prime Number: No")
