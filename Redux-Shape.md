`store = {`
`//Get all spots`
`{`
  `session: {`
    `user: {userData}`
  `},`

  `spot: {`
    `spotId: {spotData}`
   `},`

  `review: {}`
`}`

`//One Spot`
`{`
  `session: {`
    `user: {`
           `[userInfo]`
    `}`
  `},`
  `spot: {`
    `spotId: {`
      `[spotInfo]`
      `SpotImages: [`
        `{`
          `[spotImageInfo]`
        `},`
      `],`
      `User: {`
             `[userInfo]`
      `},`
    `}`
  `},`
  `review: [`
`[reviewInfo]`
`]`
`}`

`}`