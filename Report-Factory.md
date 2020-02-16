The [report factory](https://github.com/shukerov/dataforme/blob/master/src/js/factories/reportFactory.js) is the code responsible for rendering the reports.
The constructor takes in a `colorscheme` argument, which determines the color of the graphs rendered. It defaults to blue if nothing is passed in.
Upon class instantiation the presence of a `div` with an id of `report` is expected in the `DOM`.
If you inspect its constructor you will also notice that it has a `chartFactory` within it.

Here is an example of how to start using this factory:
```javascript
  // declares the factory
  const rRender = new reportFactory('facebook'); 

  // renders a subreport named
  const subreport = rRender.getSubreport('Report Example'); 
  const reportItems = [
    {
      icon: 'calendar',
      text: 'Date Joined: ',
      textBold: 'Fri May 15 2009',
      tooltip: 'Date when you started your Facebook account.'
    }
  ]

  // adds report items to our reportItems in the form of an 'icon-list'
  rRender.add(reportItems, 'icon-list', subreport);
```

The generated report from the code above would look like this:

![icon-list example](images/reportFactory/icon-list-example.png)

As you can see the `icon-list` type expects each report item to have an icon, a label, important text, and some tooltip text.

The rest of this page will contain example code for different report items, and images showing the type of content rendered:

### Big Icon List
```javascript
  const reportItems = [
    ...
    {
      icon: 'thumbs-up-fa',
      text: 'Num Likes: ',
      textBold: data.reactions.LIKE,
      tooltip: 'The number of Like reactions you have gifted people on Facebook.'
    },
    {
      icon: 'laugh-fa',
      textBold: data.reactions.HAHA,
      tooltip: 'The number of HaHa reactions you have gifted people on Facebook.'
    }
    ...
  ];
 
  rRender.add(reportItems, 'big-icon-list', subreport);
```

![big-icon-list example](images/reportFactory/big-icon-list-example.png)

### List
```javascript
  const listOfDataToDisplay = ["cats", "cats", "cat.", "kittens", "cats", "cats", "cat.", "kittens"];
  const reportItems = [{
      icon: 'shopping-bag',
      text: 'Ad Interests: ',
      type: 'list',
      listData: listOfDataToDisplay,
      tooltip: 'What Facebook thinks you are interested in.'
    }
  ];

  rRender.add(reportItems, 'list', subreport);
```

![list example](images/reportFactory/list-example.png)

### List Headings

This type of report item is probably the most flexible.
It takes a regular javascript object and turns it into the card format displayed below.
```javascript
  const dataToDisplay = {
    "Action 1": [
      {
        "What": "Some Text Here",
        "When": "Sun Sep 08 2019"
      },
      {
        "What": "European Travel", 
        "When": "Wed Aug 21 2019"
      }
    ],
    "Action 2": [ 
      {
        "What": "RPG and other random text",
        "When": "Thu Aug 08 2019"
      }
    ]
  };

  const reportItems = {
      icon: 'mouse-pointer',
      text: 'Ad Interactions: ',
      listData: dataToDisplay,
      tooltip: 'Ads you have interacted with on Facebook'
  };

  rRender.add(reportItems, 'list-headings', subreport);
```

![card example](images/reportFactory/card-example.png)
