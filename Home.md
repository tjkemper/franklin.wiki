Welcome to the franklin wiki!

# Api:

`GET` `/decks/{deckId}?page={pageNum}&size={pageSize}` returns CardData

`GET` `/decks` expects id returns Deck

`POST` `/decks` returns Deck

`PUT` `/decks/{deckId}/{cardId}` expects Card returns Card

## Stats Api

`GET` `/stats/{deckId}` returns TotalData

`GET` `/stats/{deckId}/{virtue}` returns WeekData

# Json Objects:

## Deck
```
{
  "id": string,
  "created": string //unix time stamp
}
```

## CardData
```
{
  "data": Card[],
  "next": string,
  "previous: string,
  "total": number //total number of cards in deck
}
```

## Card
```
{
  "id": number,
  "deckId": string,
  "startDate": string, //unix time stamp
  "virtueData": VirtueData[]
}
```

## VirtueData
```
{
  "virtue": string,
  "sunday": number,
  "monday": number,
  "tuesday": number,
  "wednesday": number,
  "thursday": number,
  "friday": number,
  "saturday": number
}
```

# Stats Json Objects

## TotalData
```
{
  "data": Total[]
}
```

## Total
```
{
  "virtue": string,
  "total": number
}
```


## WeekData
```
{
  "virtue": string,
  "data": Week[]
}
```

## Week
```
{
  "startDate": string,
  "count": number
}
```
