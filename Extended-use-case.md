# JatraShongi - Extended Use Case Documentation


---

## **Use case Name: Login**

**Actor:** Registered User, Server

**Scenario / Description:**

1. User opens the JatraShongi application.
2. User enters registered email/username and password.
3. System validates input format.
4. System sends authentication request to the server.
5. Server verifies credentials against the database.
6. Server generates authentication token upon successful verification.
7. Server sends authentication response to the system.
8. System stores authentication token locally.
9. User is redirected to the main dashboard.

**Exception:**

1. Invalid email format or password.
2. Incorrect credentials entered.
3. Account not found in database.
4. Account suspended or inactive.
5. Server timeout or failure.
6. Network connectivity issues.

**Precondition:**

1. User must have a registered account.
2. Server and database must be operational.
3. User must have internet connectivity.

**Post Condition:**

1. Successful -- User authenticated and redirected to main dashboard with active session.
2. Exception -- Error message displayed prompting user to check credentials or retry.

---

## **Use case Name: Request Password Reset**

**Actor:** Registered User, Server

**Scenario / Description:**

1. User navigates to login page and selects "Forgot Password" option.
2. User enters registered email address.
3. System validates email format.
4. System sends password reset request to the server.
5. Server verifies if email exists in the database.
6. Server generates unique password reset token with expiration time.
7. Server sends password reset link to user's email.
8. System displays confirmation message to check email.
9. User clicks on reset link from email.
10. System validates reset token and expiration.
11. User enters new password and confirms it.
12. System sends new password to server.
13. Server updates password in database with encryption.
14. System displays success message and redirects to login page.

**Exception:**

1. Invalid email format.
2. Email not registered in system.
3. Email service failure.
4. Reset token expired or invalid.
5. Password does not meet security requirements.
6. Password confirmation mismatch.
7. Server timeout or failure.
8. Network connectivity issues.

**Precondition:**

1. User must have a registered account with valid email.
2. Email service must be configured and operational.
3. Server and database must be operational.

**Post Condition:**

1. Successful -- Password updated successfully, user can login with new credentials.
2. Exception -- Error message shown with appropriate guidance to retry or contact support.

---

## **Use case Name: Check Stop-to-Stop Fare**

**Actor:** Registered User, Unregistered User, Server

**Scenario / Description:**

1. User navigates to fare check section.
2. User selects or enters starting bus stop.
3. User selects or enters destination bus stop.
4. System validates the selected stops.
5. System sends fare query request to the server.
6. Server retrieves fare data for the specified stops from database.
7. Server calculates fare based on distance and fare zones.
8. Server returns fare information to the system.
9. System displays fare amount, distance, and applicable bus services.

**Exception:**

1. Invalid stop selection.
2. Stops not connected by any route.
3. Fare data unavailable.
4. Server timeout or failure.
5. Network connectivity issues.

**Precondition:**

1. Bus stop data must exist in the database.
2. Fare information must be current and accurate.
3. Server must be operational.

**Post Condition:**

1. Successful -- Fare displayed with distance and bus service options.
2. Exception -- Error message shown prompting user to select valid stops.

---

## **Use case Name: Check Shortest Fare**

**Actor:** Registered User, Unregistered User, Server

**Scenario / Description:**

1. User enters source and destination locations.
2. User selects "Shortest Fare" option from route preferences.
3. System validates the input and sends request to the server.
4. Server processes the request using fare optimization algorithm.
5. Server calculates total fares for all available routes including transfer costs.
6. Server returns the most economical route with fare breakdown.
7. System displays the cheapest route with total fare, individual bus fares, and transfer details.

**Exception:**

1. Invalid source or destination entered.
2. No routes available between selected locations.
3. Fare data unavailable or outdated.
4. Server timeout or failure.
5. Network connectivity issues.

**Precondition:**

1. Route data and current fare information must exist in the database.
2. Bus fare data should be updated and accurate.

**Post Condition:**

1. Successful -- Most economical route displayed with complete fare breakdown and bus options.
2. Exception -- Error message shown prompting user to retry or modify search criteria.

---

## **Use case Name: Calculate Shortest Fare**

**Actor:** Server

**Scenario / Description:**

1. Server receives fare calculation request from the system.
2. Server queries database for all possible routes between source and destination.
3. Server retrieves current fare data for each bus service on available routes.
4. System applies cost optimization algorithm considering fare as primary factor.
5. Server calculates total fare including base fare, distance charges, and transfer costs.
6. Server compares all route options and identifies the cheapest alternative.
7. Server prepares detailed fare breakdown (individual bus costs, total fare, savings compared to other routes).
8. Optimized route data with fare information sent back to the system.

**Exception:**

1. Database query failure.
2. Missing or corrupted fare data.
3. Algorithm computation error.
4. Fare calculation mismatch.

**Precondition:**

1. Valid source and destination must be provided.
2. Current fare data for all bus services must be available in the database.
3. Route network must be properly mapped with fare zones.

**Post Condition:**

1. Successful -- Cheapest route calculated with accurate fare breakdown and returned to the system.
2. Exception -- Error logged, user notified, and alternative route suggested if available.

---

## **Use case Name: Fetch Fare Data**

**Actor:** Server

**Scenario / Description:**

1. Server receives request to fetch fare data.
2. Server connects to the fare database.
3. Server queries current fare information for all bus services.
4. Server retrieves fare zone mappings and pricing rules.
5. Server validates data integrity and completeness.
6. Server caches frequently accessed fare data for performance.
7. Server returns fare data to the requesting component.

**Exception:**

1. Database connection failure.
2. Incomplete or corrupted fare data.
3. Data validation errors.
4. Cache update failure.

**Precondition:**

1. Database must be accessible and operational.
2. Fare data must be properly structured in database.

**Post Condition:**

1. Successful -- Current fare data retrieved and available for calculations.
2. Exception -- Error logged and cached data used if available, otherwise error propagated.

---

## **Use case Name: Check Traffic**

**Actor:** Registered User, Unregistered User, Server

**Scenario / Description:**

1. User navigates to traffic information section.
2. User selects specific route or area to check traffic.
3. System sends traffic data request to the server.
4. Server fetches current traffic conditions from database or external API.
5. Server processes and analyzes traffic data for selected route/area.
6. Server returns traffic status with congestion levels.
7. System displays traffic information with visual indicators (colors, icons).
8. System shows estimated delays and alternative routes if available.

**Exception:**

1. Traffic data unavailable.
2. External API failure.
3. Invalid route selection.
4. Server timeout.
5. Network connectivity issues.

**Precondition:**

1. Traffic monitoring system must be active.
2. Route data must exist in the database.
3. Server must have access to traffic data sources.

**Post Condition:**

1. Successful -- Current traffic conditions displayed with congestion levels and alternatives.
2. Exception -- Error message shown, cached traffic data displayed if available.

---

## **Use case Name: Fetch Traffic Data**

**Actor:** Server

**Scenario / Description:**

1. Server receives traffic data request.
2. Server queries internal traffic database for recent data.
3. Server calls external traffic API if real-time data needed.
4. Server processes and normalizes traffic data from multiple sources.
5. Server applies traffic analysis algorithms.
6. Server calculates congestion levels for different routes.
7. Server updates traffic cache with latest information.
8. Server returns processed traffic data to requesting component.

**Exception:**

1. External API unavailable or timeout.
2. Data parsing errors.
3. Inconsistent data from multiple sources.
4. Cache update failure.

**Precondition:**

1. External traffic API credentials must be valid.
2. Database must be operational.
3. Traffic data structure must be properly defined.

**Post Condition:**

1. Successful -- Current traffic data retrieved, processed, and made available.
2. Exception -- Error logged, cached data used as fallback, error propagated if no fallback available.

---

## **Use case Name: Check Shortest Path**

**Actor:** Registered User, Unregistered User, Server

**Scenario / Description:**

1. User enters source and destination locations.
2. User selects "Shortest Path" option from route preferences.
3. System validates the input and sends request to the server.
4. Server processes the request using shortest path algorithm.
5. Server calculates distances for all available routes.
6. Server returns the route with minimum distance.
7. System displays the shortest route with distance breakdown, number of stops, and bus options.

**Exception:**

1. Invalid source or destination entered.
2. No routes available between selected locations.
3. Route data incomplete.
4. Server timeout or failure.
5. Network connectivity issues.

**Precondition:**

1. Route network data must exist in the database.
2. Distance information must be accurate for all routes.

**Post Condition:**

1. Successful -- Shortest distance route displayed with detailed information and bus options.
2. Exception -- Error message shown prompting user to retry or modify search criteria.

---

## **Use case Name: Check Shortest Time**

**Actor:** Registered User, Unregistered User, Server

**Scenario / Description:**

1. User enters source and destination locations.
2. User selects "Shortest Time" option from route preferences.
3. System validates the input and sends request to the server.
4. Server processes the request using routing algorithm.
5. Server calculates travel times for all available routes considering current traffic conditions.
6. Server returns the optimized route with estimated time.
7. System displays the fastest route with time breakdown, stops, and bus options.

**Exception:**

1. Invalid source or destination entered.
2. No routes available between selected locations.
3. Server timeout or failure.
4. Network connectivity issues.

**Precondition:**

1. Route data and bus schedules must exist in the database.
2. Traffic data should be available for accurate time estimation.

**Post Condition:**

1. Successful -- Fastest route displayed with detailed time estimates and bus information.
2. Exception -- Error message shown prompting user to retry or modify search criteria.

---

## **Use case Name: Calculate Shortest Time**

**Actor:** Server

**Scenario / Description:**

1. Server receives route calculation request from the system.
2. Server queries database for all possible routes between source and destination.
3. Server retrieves current traffic data and bus schedules.
4. System applies shortest path algorithm considering time as weight factor.
5. Server calculates total travel time including waiting time and transfers.
6. Server ranks routes by total time and selects the fastest option.
7. Optimized route data sent back to the system.

**Exception:**

1. Database query failure.
2. Algorithm computation error.
3. Insufficient route data.

**Precondition:**

1. Valid source and destination must be provided.
2. Route network data must be up-to-date in the database.

**Post Condition:**

1. Successful -- Fastest route calculated and returned to the system.
2. Exception -- Error logged and fallback route suggested if available.

---

## **Use case Name: View Average Bus Rating**

**Actor:** Registered User, Unregistered User, Server

**Scenario / Description:**

1. User navigates to bus information or route details section.
2. User selects specific bus service to view ratings.
3. System sends rating request to the server.
4. Server queries database for all ratings associated with the bus service.
5. Server calculates average rating from user reviews.
6. Server retrieves rating statistics (total reviews, rating distribution).
7. Server returns rating data to the system.
8. System displays average rating with visual representation (stars, numbers).
9. System shows rating breakdown and total number of reviews.
10. System displays recent user reviews and comments.

**Exception:**

1. No ratings available for selected bus.
2. Invalid bus service selection.
3. Server timeout or failure.
4. Network connectivity issues.

**Precondition:**

1. Bus service data must exist in the database.
2. Rating system must be implemented and functional.

**Post Condition:**

1. Successful -- Average rating displayed with statistics and user reviews.
2. Exception -- Message shown indicating no ratings available or error occurred.

---

## **Use case Name: Fetch Average Ratings**

**Actor:** Server

**Scenario / Description:**

1. Server receives request to fetch average ratings for specific bus service.
2. Server queries ratings database for all reviews of the bus service.
3. Server retrieves individual ratings, review counts, and timestamps.
4. Server calculates overall average rating.
5. Server computes rating distribution (5-star, 4-star, etc.).
6. Server identifies recent and helpful reviews.
7. Server prepares rating statistics and metadata.
8. Server returns compiled rating data to requesting component.

**Exception:**

1. Database query failure.
2. No ratings found for bus service.
3. Data integrity issues (invalid rating values).
4. Calculation errors.

**Precondition:**

1. Bus service must exist in the database.
2. Rating data structure must be properly defined.
3. Database must be accessible.

**Post Condition:**

1. Successful -- Average rating and statistics calculated and returned.
2. Exception -- Error logged, empty rating data returned with appropriate flag.

---

## **Use case Name: Rate Bus**

**Actor:** Registered User, Server

**Scenario / Description:**

1. User navigates to bus rating section after using a bus service.
2. User selects the bus service to rate.
3. System verifies user has used the service (optional based on business rules).
4. User selects rating (1-5 stars or similar scale).
5. User optionally adds written review/comments.
6. User submits the rating.
7. System validates rating input.
8. System sends rating data to the server.
9. Server validates user authentication and authorization.
10. Server checks for duplicate ratings from same user.
11. Server stores rating in the database.
12. Server triggers recalculation of average rating.
13. Server returns confirmation to the system.
14. System displays success message and updated rating.

**Exception:**

1. User not logged in.
2. Invalid rating value.
3. User already rated this bus service.
4. Inappropriate content in review.
5. Server timeout or failure.
6. Network connectivity issues.
7. Database update failure.

**Precondition:**

1. User must be registered and logged in.
2. Bus service must exist in the database.
3. Rating system must be operational.

**Post Condition:**

1. Successful -- Rating saved successfully, average rating updated, confirmation shown to user.
2. Exception -- Error message shown with appropriate reason and guidance.

---

## **Use case Name: Store and Calculate Average Ratings**

**Actor:** Server

**Scenario / Description:**

1. Server receives new rating submission from the system.
2. Server validates rating data and user authentication.
3. Server checks for existing rating from same user for same bus service.
4. Server stores new rating record in the database with timestamp.
5. Server retrieves all ratings for the bus service.
6. Server calculates new average rating.
7. Server updates aggregated rating statistics (total count, distribution).
8. Server updates bus service record with new average rating.
9. Server invalidates relevant caches.
10. Server logs the rating activity.
11. Server sends confirmation back to the system.

**Exception:**

1. Database connection failure.
2. Duplicate rating detection failure.
3. Average calculation error.
4. Update transaction failure.
5. Cache invalidation error.

**Precondition:**

1. Valid rating data must be provided.
2. User must be authenticated.
3. Bus service must exist in the database.
4. Database must be operational with proper transaction support.

**Post Condition:**

1. Successful -- Rating stored, average rating recalculated and updated, confirmation sent.
2. Exception -- Error logged, transaction rolled back, error message propagated to system.

---

