## [Heroku Link](https://bay-area-events-map-prototype.herokuapp.com/)

# Describe the API
Google Map API: Enable the user to find specific places of the events
 
https://maps.googleapis.com/maps/api/js?key=%REACT_APP_GOOGLE_PLACE_API_KEY%&libraries=places

# The search criteria
Enter a place name into the input box

# Summary results
## 1. React Places Autocomplete: 

1.1 geocode and get latitude and longitude using Google Maps Geocoder API

        import PlacesAutocomplete, {
          geocodeByAddress,
          getLatLng,
        } from 'react-places-autocomplete';

        geocodeByAddress(address)
          .then((results) => getLatLng(results[0]))
          .then((latLng) => {
            console.log('Target latitude & longitude', latLng);
            setLocation(latLng);
        })

1.2 The getSuggestionItemProps function will list suggestion places in the autocomplete dropdown

          <div className='autocomplete-dropdown-container'>
            {loading && <div>Loading...</div>}
            {suggestions.map((suggestion) => {
              const className = suggestion.active
                ? 'suggestion-item--active'
                : 'suggestion-item';
              return (
                <div
                  {...getSuggestionItemProps(suggestion, {
                    className,
                  })}
                >
                  <span>{suggestion.description}</span>
                </div>
              );
            })}
          </div>

## 2. GoogleMapReact: get the latitude and longitude props and show it on the map

        <GoogleMapReact
          bootstrapURLKeys={{ key: '%REACT_APP_GOOGLE_PLACE_API_KEY%' }}
          center={location.center}
          zoom={location.zoom}>
          <AnyReactComponent lat={location.center.lat} lng={location.center.lng} text='Target' />
        </GoogleMapReact>
# Detailed results
For example, when we type "s" in the input box(note: the default target place is San Jose), the page will list suggestion places in the autocomplete dropdown
![](https://user-images.githubusercontent.com/61773760/114327223-04991500-9aed-11eb-8b3a-240618ed363a.png)

If we then choose San Francisco as the input, the map will shown the target place and zoom in
![](https://user-images.githubusercontent.com/61773760/114327234-0d89e680-9aed-11eb-982d-d23d19fd2884.png)
