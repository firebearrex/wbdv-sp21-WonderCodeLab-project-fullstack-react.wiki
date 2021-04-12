## Describe the API
Google Map API: Enable the user to find specific places of the events
 
https://maps.googleapis.com/maps/api/js?key=%REACT_APP_GOOGLE_PLACE_API_KEY%&libraries=places

## The search criteria
Enter a place name into the input box

## Summary results
1. React Places Autocomplete: geocode and get latitude and longitude using Google Maps Geocoder API

    `    import PlacesAutocomplete, {
      geocodeByAddress,
      getLatLng,
    } from 'react-places-autocomplete';`

        geocodeByAddress(address)
          .then((results) => getLatLng(results[0]))
          .then((latLng) => {
            console.log('Target latitude & longitude', latLng);
            setLocation(latLng);
        })

2. GoogleMapReact: get the latitude and longitude props and show it on the map

        <GoogleMapReact
          bootstrapURLKeys={{ key: '%REACT_APP_GOOGLE_PLACE_API_KEY%' }}
          center={location.center}
          zoom={location.zoom}>
          <AnyReactComponent lat={location.center.lat} lng={location.center.lng} text='Target' />
        </GoogleMapReact>
## Detailed results
For example, when we type "s" in the input box, the page will list suggestion items in the autocomplete dropdown

