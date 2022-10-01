**1. Explain what the simple List component does.**


This List Component is used to display an unordered List with some texts as List items.
WrappedListComponent creates an unordered list. It takes an array (items) of strings(text) as props. 
For each item in the array, it maps through all and displays their content on the screen with a background color of 'Red'.
If one item is selected, then it displays it with a different background color (Green). 
The user can click on an item and it will get selected and will get background color of Green.
***

***

**2. What problem / warnings are there with code?**


Syntax Error in 

useState() : const [setSelectedIndex, selectedIndex] = useState(); setSelectedIndex should be 2nd params because value store in setSelected will update our state. 
const[selectedIndex,setSelectedIndex]=useState(); this is the correct syntax.


Type Error in

shape() function shapeOf() is not any function
WrappedListComponent.propTypes = {
  items: PropTypes.arrayOf(
    PropTypes.shape({
      text: PropTypes.string.isRequired,
    })
  ),
};

***


