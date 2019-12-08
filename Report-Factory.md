The [report factory](https://github.com/shukerov/dataforme/blob/master/src/js/factories/reportFactory.js) is the code responsible for rendering the reports.
The constructor takes in a colorscheme argument, which determines the color of the graphs rendered. It defaults to blue if nothing is passed in.
Upon class instantiation the presence of a `div` with an id of `report` is expected in the `DOM`.
If you inspect its constructor you will also notice that it has a `chartFactory` within it.

Here is an example of how to start using this factory:
```javascript
  const rRender = new reportFactory('facebook'); // declares the factory

  const subreport = rRender.getSubreport('Report Example'); // renders a subreport named
  const reportItems = [
    {
      icon: 'calendar',
      text: 'Date Joined: ',
      textBold: 'Fri May 15 2009',
      tooltip: 'Date when you started your Facebook account.'
    }
  ]

  rRender.add(reportItems, 'icon-list', subreport); // adds report items to our reportItems in the form of an 'icon-list'
```

The generated report from the code above would look like this:
![basic reportFactory usage example](images/reportFactory/report-example1.png)

The rest of this page will contain example code, and images showing the type of content rendered:


