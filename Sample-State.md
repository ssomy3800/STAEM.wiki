```js
{
  entities: {
     users: {
      1:{
        id: 1,
        username: "abc",
        img_url: url,
        cartId: 1,
        gameId: [2,4],
        
      },
      2:{
        id: 2,
        username: "aca",
        img_url: url,
        cartId: 2,
        gameId: [1],
        
      },
      3:{
        id: 3,
        username: "aaa",
        img_url: url,
        cartId: 3,
        gameId: [1,3],
        
      }
    }

    game:{
      1:{
        title: "Wither3: Wild Hunt ",
        price: 49.99,
        rate: 4.7,
        description: "its awesome!"
      },
      2:{
        title: "Lost Ark",
        price: 0,
        rate: 4.5,
        description: "its awesome!",
      },
      3:{
        title: "CS:GO",
        price: 49.99,
        rate: 4.7,
        description: "its awesome!",
      }
    }
    cart:{
      1:{
        userId: 1,
        gameId: 3
      },
      2:{
        userId: 1,
        gameId: 2
      },
      3:{
        userId: 3,
        gameId: 2,4
      }
    }
    comments:{
      1:{
        userId:1,
        body: "aaa"
      },
      2:{
        userId:3,
        body: "bbb"
      }
    }

    likes:{
      1:{
        userId:1
      },
      2:{
        userId:2
      }
    }
}





```