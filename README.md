# 🎵 Dow Jones Musical Market

A creative sonification of the stock market that transforms the 30 Dow Jones Industrial Average companies into a musical composition.

[**🎹 Try it Live!**](https://your-username.github.io/dow-musical-market/)

## What It Does

Each of the 30 Dow Jones companies is assigned one of the 12 musical notes (C, C#, D, D#, E, F, F#, G, G#, A, A#, B). The stock's daily performance determines which octave it plays in:

- **Positive performance** → Higher octaves (higher pitch)
- **Negative performance** → Lower octaves (lower pitch)
- **Magnitude of change** → Determines how extreme the octave shift

The result is a unique "song" that represents the day's market activity!

## Features

✨ **Real-time Market Data** - Fetches live stock prices from Alpha Vantage API  
🎼 **Musical Mapping** - Each company gets a unique note  
🎨 **Visual Display** - Color-coded cards show gains (green) and losses (red)  
🔊 **Audio Playback** - Sequential playback with visual highlighting  
📊 **Performance Tracking** - See exact percentage changes  
💾 **Data Flexibility** - Use real API data or instant demo mode

## How to Use

1. **Load Data**: Click "Load Market Data"
2. **API Key** (optional): Enter your free Alpha Vantage API key for real data
   - Get one at: https://www.alphavantage.co/support/#api-key
   - Or skip and use demo data
3. **Play**: Click "Play Song" to hear the market!
4. **Listen**: Each stock plays sequentially, showing which company is currently playing

## Technical Details

**Built with:**
- Vanilla JavaScript (no frameworks!)
- Tone.js for audio synthesis
- Alpha Vantage API for market data
- Local Storage for API key persistence

**Note Mapping:**
- 30 companies mapped to 12 musical notes (rotating assignment)
- Octave range: 1-6 (based on performance percentage)
- Playback speed: 300ms per note

**API Limitations:**
- Free tier: 25 API calls per day
- Rate limit: 5 calls per minute
- Loading 30 stocks takes ~6 minutes

## Demo Mode

Don't want to wait or use an API key? Demo mode generates random performance data instantly so you can hear how it works right away!

## Browser Compatibility

Works best on:
- ✅ Chrome/Edge (desktop)
- ✅ Firefox (desktop)
- ✅ Safari (desktop)
- ⚠️ Mobile browsers (may have audio restrictions)

## Future Ideas

- [ ] Add S&P 500 support with filtering options
- [ ] Historical playback (compare different days)
- [ ] Export audio as MP3
- [ ] Different instrument sounds (piano, synth, strings)
- [ ] Sector-based grouping
- [ ] Volume based on trading volume
- [ ] Tempo based on market volatility

## Contributing

Found a bug? Have an idea? Feel free to open an issue or submit a pull request!

## License

MIT License - Feel free to use and modify!

## Credits

Created as an experimental project to explore data sonification and creative market visualization.

---

**Disclaimer**: This is an artistic/educational project. Not financial advice. Stock data may be delayed or inaccurate.
