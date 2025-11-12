# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Share Registry** is a comprehensive share management system for tracking equity ownership, transactions, and cap table management. This system handles:

- Shareholder records and ownership tracking
- Share issuance, transfers, and cancellations
- Vesting schedules and equity plans
- Cap table calculations and reporting
- Compliance and audit trails
- Share certificate generation

## Development Setup

Since this is a new project, you'll need to initialize the project structure:

1. **Create project structure**:
   ```
   app/              # Core application code
   ├── models/       # Data models (shareholders, shares, transactions)
   ├── services/     # Business logic
   ├── api/          # API endpoints
   ├── utils/        # Utility functions
   └── reports/      # Report generation
   tests/            # Test files
   scripts/          # Utility scripts (data migration, imports)
   config/           # Configuration files
   docs/             # Documentation
   data/             # Data files and exports
   templates/        # Certificate and document templates
   ```

2. **Initialize development environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On macOS/Linux
   pip install -r requirements.txt  # Once created
   ```

3. **Core dependencies** (when requirements.txt is created):
   - Web framework: `fastapi`, `uvicorn`
   - Database: `sqlalchemy`, `alembic`, `psycopg2-binary`
   - Data validation: `pydantic`
   - PDF generation: `reportlab` or `weasyprint`
   - Excel/CSV: `pandas`, `openpyxl`
   - Testing: `pytest`, `pytest-cov`
   - Linting: `ruff`, `black`, `mypy`

## Development Standards

This project follows strict development standards:

- **Type Annotations**: All functions must have type hints
- **Documentation**: Use Google Style Docstrings
- **Testing**: Write tests using pytest (minimum 80% coverage)
- **Linting**: Use ruff for linting
- **Formatting**: Use black for code formatting
- **Database Migrations**: All schema changes via Alembic migrations
- **API Standards**: Follow REST principles, use Pydantic models
- **Security**: Never log sensitive data, use environment variables for secrets

## Common Commands

Once the project is set up, use these commands:

```bash
# Run tests
pytest

# Run tests with coverage
pytest --cov=app --cov-report=html

# Lint code
ruff check .

# Format code
black .

# Type checking
mypy app/

# Run development server
uvicorn app.main:app --reload

# Create database migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head
```

## Architecture Guidelines

### Core Components

1. **Data Models** (`app/models/`):
   - `shareholder.py` - Shareholder information
   - `share_class.py` - Share class definitions (common, preferred, options)
   - `holding.py` - Current ownership positions
   - `transaction.py` - Share transactions (issuance, transfer, cancellation)
   - `vesting_schedule.py` - Vesting schedules and tracking
   - `document.py` - Share certificates and agreements

2. **Services** (`app/services/`):
   - `registry_service.py` - Core registry operations
   - `transaction_service.py` - Transaction processing
   - `vesting_service.py` - Vesting calculations
   - `cap_table_service.py` - Cap table calculations
   - `certificate_service.py` - Certificate generation
   - `compliance_service.py` - Compliance checks

3. **API Endpoints** (`app/api/`):
   - `/shareholders` - Shareholder CRUD
   - `/shares` - Share class management
   - `/transactions` - Transaction recording
   - `/cap-table` - Cap table views
   - `/certificates` - Certificate generation
   - `/reports` - Various reports

4. **Reports** (`app/reports/`):
   - Cap table reports (fully diluted, current)
   - Shareholder lists
   - Transaction history
   - Vesting reports
   - Compliance reports

### Key Business Rules

1. **Share Transactions**:
   - All transactions must maintain audit trail
   - Transfers require both parties' consent
   - Share balances must always reconcile
   - Transactions are immutable (corrections via new transactions)

2. **Vesting**:
   - Support cliff and monthly/quarterly vesting
   - Track acceleration events
   - Calculate vested vs unvested shares

3. **Cap Table**:
   - Calculate fully diluted ownership
   - Track conversion rights (preferred to common)
   - Handle option pools and reserves

4. **Compliance**:
   - Maintain complete audit trail
   - Track all certificate issuances
   - Record all shareholder communications

## Database Schema

### Core Tables

- `shareholders` - Shareholder master records
- `share_classes` - Share class definitions
- `holdings` - Current ownership positions
- `transactions` - All share transactions
- `vesting_schedules` - Vesting schedules
- `certificates` - Issued certificates
- `audit_log` - Comprehensive audit trail

## Security Considerations

- **Authentication**: Implement role-based access control
- **Authorization**: Restrict sensitive operations (issuance, transfers)
- **Audit Trail**: Log all data modifications
- **Data Privacy**: Protect shareholder personal information
- **Encryption**: Encrypt sensitive data at rest
- **API Security**: Use API keys, rate limiting

## Important Notes

- This is a brand new project - no existing code
- Financial data requires high accuracy - implement comprehensive testing
- Maintain complete audit trail for compliance
- Follow accounting principles for transaction recording
- Consider multi-currency support from the start
- Plan for integration with accounting systems
- Design for scalability (multiple entities/companies)

## Testing Strategy

1. **Unit Tests**: Test individual functions and methods
2. **Integration Tests**: Test API endpoints and database operations
3. **Business Logic Tests**: Verify cap table calculations, vesting logic
4. **Edge Cases**: Test boundary conditions, error handling
5. **Data Integrity**: Verify transaction reconciliation

## Deployment Considerations

- Use PostgreSQL for production database
- Implement database backups (daily minimum)
- Set up monitoring and alerting
- Plan for data migration from existing systems
- Consider staging environment for testing
- Document rollback procedures

## Future Enhancements

- [ ] Digital signature integration for transfers
- [ ] Automated vesting notifications
- [ ] Integration with cap table visualization tools
- [ ] Waterfall analysis for exit scenarios
- [ ] 409A valuation tracking
- [ ] Option exercise workflow
- [ ] Electronic certificate delivery
- [ ] Shareholder portal
