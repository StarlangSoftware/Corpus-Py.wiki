+ [Corpus](#corpus)
+ [TurkishSplitter](#turkishsplitter)

## Corpus

Bir derlemi hafızaya atmak için

	a = Corpus("derlem.txt")

Bu derlem eğer noktalarla bölünmüş fakat cümlelere bölünmemiş ise

	Corpus(self, fileName=None, splitterOrChecker=None)

Derlemdeki cümle sayısı

	sentenceCount(self) -> int

Derlemdeki i. cümle ise

	getSentence(self, index: int) -> Sentence

## TurkishSplitter

Türkçe . kurallarına göre cümlelere ayırmak için TurkishSplitter sınıfı kullanılır.

	split(self, line: str) -> list
