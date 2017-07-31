Welcome to the franklin wiki!

Api:

GET /decks/{id}?page={pageNum}&size={pageSize}  returns CardData


Json Objects:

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