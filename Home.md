Welcome to the franklin wiki!

Api:

GET /decks/{id}?page={pageNum}&size={pageSize}  returns CardData

POST /decks returns Deck

Json Objects:

Deck
{
"deckId": number
}

CardData
{
"data": Card[],
"next": string,
"previous: string
}

Card
{
"id": number,
"deckId": number,
"startDate": date,
"virtueData": string
}