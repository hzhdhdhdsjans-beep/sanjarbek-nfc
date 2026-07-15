# 🌍 Multi-Timezone Digital Clock

A beautiful and interactive digital clock that displays the current time in multiple time zones around the world!

## 🌟 Features

✅ **Multiple Timezones**
- Display clocks for any timezone
- 50+ major cities included
- Search functionality for quick access

✅ **Local Time Display**
- Always show your local time first
- Large, easy-to-read format
- Prominent display

✅ **Real-time Updates**
- Updates every second
- Smooth animations
- Live time synchronization

✅ **Complete Information**
- Current time (HH:MM:SS)
- Full date (MM/DD/YYYY)
- Day of the week
- UTC offset display

✅ **User-Friendly**
- One-click timezone addition
- Easy timezone removal
- Search to find cities quickly
- Persistent storage (saves your clocks)

✅ **Responsive Design**
- Works on desktop, tablet, and mobile
- Beautiful gradient background
- Smooth animations and transitions
- Touch-friendly buttons

## 🚀 How to Use

### 1. **Open the Application**
```
Simply open index.html in your browser
```

### 2. **View Local Time**
- Your local time is displayed at the top
- Shows current time, date, and day

### 3. **Add Timezones**
- Click "+ Add Timezone" button
- Search for a city or country
- Click on the result to add
- The clock appears instantly

### 4. **Remove Timezones**
- Click the "×" button on any timezone card
- Clock is removed immediately

### 5. **Search Timezones**
- Type in the search box
- Results filter in real-time
- Select from available options

## 🕐 Available Timezones

### Africa
- Cairo
- Johannesburg
- Lagos
- Nairobi

### America
- New York
- Chicago
- Denver
- Los Angeles
- Anchorage
- Toronto
- Mexico City
- Buenos Aires
- São Paulo

### Asia
- India (Kolkata)
- Bangkok
- Hong Kong
- Shanghai
- Tokyo
- Seoul
- Singapore
- Jakarta
- Manila
- Dubai
- Karachi
- Tehran
- Jerusalem
- Almaty
- **Tashkent (Uzbekistan)**

### Europe
- London
- Paris
- Berlin
- Madrid
- Rome
- Amsterdam
- Brussels
- Vienna
- Prague
- Warsaw
- Moscow
- Istanbul
- Athens
- Stockholm

### Australia & Pacific
- Sydney
- Melbourne
- Brisbane
- Perth
- Auckland
- Fiji
- Honolulu

## 💾 Features in Detail

### Local Storage
- Your timezone selections are automatically saved
- Clocks persist even after closing the browser
- Loads your preferences instantly on page load

### Real-time Updates
- Updates every 1000ms (1 second)
- Accurate time calculation using JavaScript Date API
- Proper timezone conversion with Intl API

### Search Functionality
- Search by city name
- Real-time filtering
- Prevents duplicate timezones
- Shows all available options

### UTC Offset Display
- Shows offset from UTC (±HH:MM)
- Automatically calculated
- Accounts for daylight saving time

## 🎨 UI Components

### Clock Card
```
┌─────────────────────┐
│      City Name      │  ← Timezone name
│      HH:MM:SS       │  ← Time in large font
│    MM/DD/YYYY       │  ← Date
│    Day Name         │  ← Day of week
│   UTC±HH:MM         │  ← UTC offset
│         ×           │  ← Remove button
└─────────────────────┘
```

### Local Time Card
- Highlighted with gradient
- Always visible
- Spans full width on desktop
- Shows local timezone information

### Search Interface
- Expandable search overlay
- Real-time results
- Close button
- Keyboard support (Enter key)

## 🔧 Technical Details

### Technologies Used
- **HTML5** - Structure
- **CSS3** - Styling with gradients and animations
- **JavaScript (ES6+)** - Functionality
- **Intl API** - Timezone conversion
- **LocalStorage API** - Persistent storage

### Key Classes & Methods

**MultiTimezoneClock Class**
- `updateClocks()` - Update all clock displays
- `addTimezone()` - Add new timezone
- `removeTimezone()` - Remove timezone
- `getUTCOffset()` - Calculate UTC offset
- `saveToStorage()` - Save to localStorage
- `loadFromStorage()` - Load from localStorage
- `filterTimezones()` - Search functionality

### Timezone Handling
Uses JavaScript's `Intl.DateTimeFormat` API for accurate timezone conversion:
```javascript
const formatter = new Intl.DateTimeFormat('en-US', {
    timeZone: 'Asia/Tokyo',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
});
```

## 📱 Responsive Breakpoints

- **Desktop** (>768px): Multi-column grid layout
- **Tablet** (768px): 2-column layout
- **Mobile** (<480px): Single column layout

## ⚡ Performance

- Minimal DOM updates
- Efficient event handling
- Cached timezone data
- Optimized re-renders
- Smooth 60fps animations

## 🎯 Use Cases

1. **Global Teams** - Monitor work times across offices
2. **International Business** - Schedule meetings across zones
3. **Travel Planning** - Check times before calling
4. **Programming** - Debug timezone-related issues
5. **Learning** - Understand how timezones work

## 🐛 Troubleshooting

### Times not updating?
1. Check browser console for errors
2. Ensure JavaScript is enabled
3. Try refreshing the page
4. Clear browser cache

### Timezone not found?
1. Try searching with different keywords
2. Use the city name instead of country
3. Check spelling carefully

### Times showing incorrectly?
1. Check your system time
2. Verify timezone is correct
3. Try a different timezone to compare

### Storage not working?
1. Check if localStorage is enabled
2. Try incognito/private mode
3. Clear browser storage

## 🎨 Customization

### Change Colors
Edit `clock-style.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Add More Timezones
Edit `clock-script.js` in the `TIMEZONES` array:
```javascript
{ name: 'Asia/Bangkok', label: 'Bangkok' }
```

### Modify Update Frequency
Change the interval in constructor:
```javascript
setInterval(() => this.updateClocks(), 500); // Update every 500ms
```

### Customize Time Format
Modify `updateTimeDisplay()` method to change time format.

## 📊 Statistics

- **50+ Timezones** supported
- **Real-time** updates every second
- **100% JavaScript** - No external dependencies
- **Fully Responsive** - Mobile to desktop
- **Persistent Storage** - Browser localStorage

## 🌐 Browser Support

- Chrome 24+
- Firefox 29+
- Safari 10+
- Edge 12+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

Open source - Free to use and modify

## 🤝 Contributing

Have suggestions? Feel free to add more timezones or features!

## 📞 Support

For issues or questions:
- Check browser console for errors
- Review the troubleshooting section
- Test in a different browser

---

**Enjoy keeping track of time across the world! 🌍⏰**