## Description

This pull request introduces two comprehensive smart contracts for the Green Transportation Network platform. The contracts enable decentralized coordination of sustainable transportation options and community advocacy for environmental impact.

## Contracts Added

### mobility-coordination.clar (326 lines)
A comprehensive contract for managing shared transportation resources including:

**Core Features:**
- **Member Management**: Register cooperative members with reputation tracking
- **Vehicle Registry**: Register and track bikes, EVs, and other shared vehicles
- **Booking System**: Real-time availability tracking and reservation management
- **Maintenance Coordination**: Schedule and track vehicle maintenance activities
- **Resource Management**: Track vehicle status (available, in-use, maintenance, retired)

**Key Functions:**
- `register-member` - Join the transportation cooperative
- `register-vehicle` - Add vehicles to the shared pool
- `book-vehicle` - Reserve vehicles for specified durations
- `complete-booking` - End rental and return vehicle to available status
- `set-vehicle-maintenance` - Mark vehicles for maintenance
- `update-vehicle-location` - Update real-time vehicle positions
- `update-daily-rate` - Adjust pricing for vehicle rentals

### sustainability-advocacy.clar (394 lines)
Manages environmental impact tracking and community advocacy programs:

**Core Features:**
- **Carbon Footprint Tracking**: Monitor and calculate carbon savings from sustainable transportation choices
- **Advocacy Campaigns**: Create and manage community campaigns for transit improvements
- **Equity Programs**: Subsidized access programs for low-income community members
- **Incentive Distribution**: Reward system for sustainable transportation adoption
- **Educational Content**: Track educational resources and community engagement

**Key Functions:**
- `register-carbon-footprint` - Initialize user's environmental tracking
- `log-sustainable-trip` - Record trips and calculate carbon savings
- `create-advocacy-campaign` - Launch community advocacy initiatives
- `sign-campaign` - Support campaigns with digital signatures
- `create-equity-program` - Establish subsidized access programs
- `apply-to-equity-program` - Request participation in equity programs
- `claim-subsidy` - Access subsidized transportation benefits
- `distribute-incentive` - Reward sustainable transportation choices

## Technical Implementation

### Data Structures
- Maps for vehicles, bookings, members, campaigns, and equity programs
- Comprehensive tracking of timestamps, status, and relationships
- Efficient nonce-based ID generation for all entities

### Security Features
- Owner authorization checks for sensitive operations
- Member verification for resource access
- Status validation to prevent invalid state transitions
- Input validation for all user-supplied data

### Best Practices
- Clean separation of concerns between coordination and advocacy
- No cross-contract dependencies
- Read-only functions for efficient data queries
- Proper error handling with descriptive error codes
- Clear documentation and comments throughout

## Contract Stats
- **Total Lines**: 720 lines of Clarity code
- **Public Functions**: 24 (11 in mobility-coordination, 13 in sustainability-advocacy)
- **Read-Only Functions**: 17 (7 in mobility-coordination, 10 in sustainability-advocacy)
- **Data Maps**: 12 comprehensive data structures
- **Constants**: 20 error codes and status types

## Testing
All contracts pass `clarinet check` validation with proper Clarity syntax.

## Use Cases Enabled
1. Community bike-sharing cooperatives with transparent tracking
2. Electric vehicle cooperative management and scheduling
3. Carbon footprint monitoring for sustainable commuters
4. Public transit advocacy campaign coordination
5. Low-income transportation equity program administration
6. Educational content distribution for sustainable mobility

## Future Enhancements
- Integration with GPS/location services for real-time tracking
- Advanced analytics for carbon savings visualization
- Community reputation scoring systems
- Multi-signature campaign approvals
- Dynamic pricing based on demand and availability
