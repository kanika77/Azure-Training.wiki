Welcome to the Azure-Training wiki!
Controller

 [Authorize(Roles = "Administrator, Supervisor")]
        public async Task<ObjectResult> GetAsync()
        {
           
            ObjectResult result;
            try
            {
                IList<Acatpla> assignplantoCatDto = await assigncategorytoplanservice.ReadAsync(null,null,null).ConfigureAwait(false);
                IEnumerable<AssignCategorytoPlan> assignPlantoCatList = mapper.Map<IList<Acatpla>, IEnumerable<AssignCategorytoPlan>>(assignplantoCatDto);
                result = new ObjectResult(assignPlantoCatList)
                {
                    StatusCode = StatusCodes.Status200OK
                };
            }
            catch (ArgumentException)
            {
                result = new ObjectResult(null)
                {
                    StatusCode = StatusCodes.Status400BadRequest
                };

            }
            return result;
        }

========================================================================================================================================